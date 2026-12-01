# 2.3 — When Things Fail

> **Module 2 · The agent loop**
> Reading time: ~25 minutes
> You'll learn: the kinds of failure an agent loop meets, which ones to retry and which
> never to retry, how exponential backoff with jitter works, how production harnesses
> classify errors into recovery strategies, and how to keep tool failures from ever
> crashing the loop.

---

## Failure is the normal case

A long agent run makes dozens or hundreds of model calls and tool calls. At that scale,
something *will* go wrong in most sessions: the provider is overloaded, you hit a rate limit,
the Wi-Fi drops, the model emits broken JSON, a tool crashes. A harness that crashes on any of
these is unusable. A harness that blindly retries all of them wastes money and can loop
forever.

The core skill is **classification**: for each failure, decide which of a small number of
recovery strategies applies.

| Strategy | When | Example |
|---|---|---|
| **Retry the same request later** | The failure is temporary and not your fault | 429 rate limit, 503 overloaded, connection reset |
| **Change the request, then retry** | The request itself is the problem, but fixably | Context too long → compact; image too big → shrink |
| **Switch credential or model** | This account/model can't serve it, another might | Billing exhausted on one key, model not found |
| **Feed it back to the model** | The *model's output* was the problem | Bad tool name, malformed arguments |
| **Stop and tell the user** | Nothing automatic will fix it | Invalid API key, content refused |

Let's go through the main families.

---

## Part 1: Provider errors. To retry or not?

### The HTTP status code rule of thumb

When a model API call fails, the HTTP status code is your first clue:

| Status | Meaning | Retry? |
|---|---|---|
| 400 | Bad request: your payload is malformed | **No**, the same payload fails again |
| 401 / 403 | Not authenticated / not allowed | **No** (maybe refresh credentials first) |
| 404 | Model or endpoint not found | **No** |
| 408 | Request timeout | Yes |
| 413 | Payload too large | **Change the request** (shrink), then retry |
| 429 | Too many requests (rate limited) | Yes, after waiting |
| 500 / 502 / 503 / 504 | Server-side problem | Yes |
| 529 | Overloaded (used by some providers) | Yes, after waiting |

The principle: **4xx means "your request is wrong", 5xx means "our server is having a bad
time"**, with 408 and 429 as the important exceptions in the 4xx range. omp encodes exactly
this as a tiny function:

```ts
// omp — packages/ai/src/error/retryable.ts
/**
 * Whether a numeric HTTP status is in the canonical transient/retryable set:
 * 408 (Request Timeout), 429 (Too Many Requests), and any 5xx.
 */
export function isTransientStatus(status: number | undefined): boolean {
	return status !== undefined && (status === 408 || status === 429 || status >= 500);
}
```

### Beyond status codes

Status codes aren't enough in practice. A streaming connection can die with no status code at
all ("socket closed unexpectedly"). A gateway can return 400 for something that's actually a
temporary glitch. A server might explicitly say "don't retry this". omp's full retry predicate
handles these cases, and its doc comment is a compact lesson in retry policy:

```ts
// omp — packages/ai/src/error/retryable.ts (trimmed)
/**
 * Whether a provider stream error should be retried against the same credential.
 *
 * Account-level usage/quota limits are deliberately treated as **non**-retryable
 * here — they are owned by the credential-rotation layer [...], not this
 * seconds-scale provider backoff.
 *
 * Every 4xx other than 408/429 is terminal: a request the provider rejected
 * as malformed, unauthorized, or unentitled fails identically on replay.
 *
 * A captured `x-should-retry` response header overrides the status and text
 * heuristics below: a server or gateway that already retried and answered
 * `false` must not be replayed by provider retry loops.
 */
export function isProviderRetryableError(error: unknown): boolean {
	if (!(error instanceof Error)) return false;
	if (isUsageLimit(error)) return false;
	const verdict = getShouldRetryFromHeaders(getHeadersFromError(error));
	if (verdict !== undefined) return verdict;
	const httpStatus = status(error);
	if (httpStatus !== undefined && httpStatus >= 400 && httpStatus < 500 && httpStatus !== 408 && httpStatus !== 429) {
		// Aliyun's multimodal gateway 400s are flaky, not malformed — the same
		// payload succeeds on replay (see the pattern's rationale in flags.ts).
		return ALIYUN_MM_GATEWAY_PATTERN.test(error.message);
	}
	const msg = error.message.toLowerCase();
	if (
		isUnexpectedSocketCloseMessage(msg) ||
		isTransientTransportMessage(msg) ||
		TRANSIENT_TRANSPORT_PATTERN.test(msg) ||
		// ... several more transient-pattern checks ...
		isTransientStreamDropError(error)
	) {
		return true;
	}
	return isRetryableError(error);
}
```

The order of checks is the lesson:

1. **Quota exhausted? Not retryable here.** If your account is out of credits, waiting 4
   seconds won't help. That belongs to a different layer (switch accounts, or tell the user).
2. **Did the server say?** The `x-should-retry` header is the server's explicit opinion, and it
   beats every heuristic.
3. **4xx (except 408/429)? Not retryable**, with one documented exception for a specific flaky
   gateway. (Real-world code always has exceptions like this. What matters is that they're
   *named and explained*, not scattered.)
4. **Known transient network or stream patterns? Retryable.**
5. **Otherwise**, fall back to a general check.

### Classify once, attach the strategy

Hermes takes classification further. Instead of a yes/no "retryable?", it maps every error to
a named **reason**, and each reason implies a recovery strategy. Part of its enum:

```python
# hermes — agent/error_classifier.py (excerpt of the FailoverReason enum)
class FailoverReason(enum.Enum):
    """Why an API call failed — determines recovery strategy."""
    auth = "auth"                        # Transient auth (401/403) — refresh/rotate
    auth_permanent = "auth_permanent"    # Auth failed after refresh — abort
    billing = "billing"                  # 402 or confirmed credit exhaustion — rotate immediately
    rate_limit = "rate_limit"            # 429 or quota-based throttling — backoff then rotate
    overloaded = "overloaded"            # 503/529 — provider overloaded, backoff
    server_error = "server_error"        # 500/502 — internal server error, retry
    timeout = "timeout"                  # Connection/read timeout — rebuild client + retry
    context_overflow = "context_overflow"  # Context too large — compress, not failover
    payload_too_large = "payload_too_large"  # 413 — compress payload
    model_not_found = "model_not_found"  # 404 or invalid model — fallback to different model
    content_policy_blocked = "content_policy_blocked"  # Provider safety filter rejected this prompt — deterministic per-request, don't retry unchanged
    format_error = "format_error"        # 400 bad request — abort or strip + retry
    # ... about 20 more, including provider-specific ones ...
    unknown = "unknown"                  # Unclassifiable — retry with backoff
```

And the classified error carries **recovery hints** so the retry loop doesn't have to
re-derive them:

```python
# hermes — agent/error_classifier.py
class ClassifiedError:
    """Structured classification of an API error with recovery hints."""

    reason: FailoverReason
    status_code: Optional[int] = None
    provider: Optional[str] = None
    model: Optional[str] = None
    message: str = ""
    error_context: dict[str, Any] = field(default_factory=dict)

    # Recovery hints — the retry loop checks these instead of re-classifying.
    retryable: bool = True
    should_compress: bool = False
    should_rotate_credential: bool = False
    should_fallback: bool = False
```

This is a great pattern to copy: **separate "what went wrong" (classification) from "what to
do about it" (the retry loop)**, and connect them with a small set of boolean hints. The
classifier can get very detailed (hermes's is long, full of provider-specific text patterns)
while the loop stays simple: "if `should_compress`, compress; if `should_rotate_credential`,
rotate; if `retryable`, back off and retry; else stop."

Two entries deserve a second look:

- `context_overflow`: "compress, not failover". The request is too big. Retrying won't help,
  and neither will switching models. Shrink the context (chapter 4.4). opencode has the same
  path (chapter 1.1: `Outcome.Compacted`).
- `content_policy_blocked`: "deterministic per-request, don't retry unchanged". The provider's
  safety filter rejected the content. The exact same request will be rejected again. Retrying
  it in a loop wastes money and may look like abuse.

---

## Part 2: How to wait. Exponential backoff with jitter

When you do retry, *how long* you wait matters a lot.

- **Retry immediately?** If the server is overloaded, you're adding load and will likely fail
  again.
- **Fixed delay (say, 5 seconds)?** Better, but if a thousand clients all failed at the same
  moment, they all retry at the same moment too: the **thundering herd**.

The standard answer is **exponential backoff with jitter**:

- **Exponential:** wait 1s, then 2s, then 4s, then 8s… Each failure doubles the wait, so a
  struggling server gets more breathing room.
- **Cap:** never wait more than some maximum (e.g. 60s) per attempt.
- **Jitter:** add randomness so clients that failed together spread out.

Hermes's implementation, verbatim:

```python
# hermes — agent/retry_utils.py
def jittered_backoff(attempt: int, *, base_delay: float = 5.0, max_delay: float = 120.0, jitter_ratio: float = 0.5) -> float:
    """min(base * 2^(attempt-1), max_delay) + uniform jitter in
    [0, jitter_ratio * delay]. ``attempt`` is 1-based."""
    global _jitter_counter
    with _jitter_lock:
        _jitter_counter += 1
        tick = _jitter_counter

    exponent = max(0, attempt - 1)
    delay = max_delay if (exponent >= 63 or base_delay <= 0) else min(base_delay * (2 ** exponent), max_delay)

    # Seed from time + counter so coarse clocks still decorrelate.
    seed = (time.time_ns() ^ (tick * 0x9E3779B9)) & 0xFFFFFFFF
    return delay + random.Random(seed).uniform(0, jitter_ratio * delay)
```

With the defaults: attempt 1 → 5s (+ up to 2.5s jitter), attempt 2 → 10s, 3 → 20s, 4 → 40s,
5 → 80s, 6+ → 120s (the cap). Two small robustness details: `exponent >= 63` guards against
`2 ** exponent` becoming absurdly huge, and the jitter seed mixes in a counter so that two
threads asking at the same instant still get different random numbers.

### Honoring `Retry-After`, but not blindly

Servers often tell you how long to wait, in a `Retry-After` header. You should respect it.
But opencode adds a sensible cap, because a buggy or hostile server could say "retry after 48
hours":

```ts
// opencode — packages/core/src/model-retry.ts
/** Bound provider-requested delays so a hostile or buggy retry-after cannot stall a call for hours. */
const RETRY_AFTER_MAX = Duration.toMillis("15 minutes")
```

opencode's main schedule, with its comment, is a model of how to document a retry policy:

```ts
// opencode — packages/core/src/model-retry.ts
// Exponential from 2s capped at 10s per gap, for 10 retries: 2, 4, 8, then 10 × 7, about 84s of
// waiting when every attempt fails (67–101s with jitter). `min` takes the faster schedule, so the
// cap applies per gap; `max` with `recurs` bounds the count.
const schedule = Schedule.max([
  Schedule.min([Schedule.exponential("2 seconds"), Schedule.spaced("10 seconds")]),
  Schedule.recurs(10),
]).pipe(
  Schedule.jittered,
  // ... then: use the provider's Retry-After as a minimum, if it gave one ...
)
```

The comment tells you the **total worst-case wait** (~84 seconds). That's the number a user
actually experiences when the provider is down, and it's the number to think about when you
design a policy.

### Different failures, different budgets

opencode doesn't use one retry budget for everything:

```ts
// opencode — packages/core/src/model-retry.ts (comments, trimmed)

// This machine has no network path to the provider: the host name didn't resolve, or there is no route or interface.
// While that lasts every attempt fails before reaching the provider, and the outage behind it (a router restart, a
// dropped VPN, a laptop between networks) usually outlasts the general allowance, so these retry on their own budget:
// exponential from 2s capped at 30s per gap, for up to an hour after the first one. [...]
const UNREACHABLE_CODES = new Set(["ENOTFOUND", "EAI_AGAIN", "ENETUNREACH", "EHOSTUNREACH", "ENETDOWN"])
export const UNREACHABLE_WINDOW = Duration.hours(1)

// A timed-out attempt already waited minutes before failing, so the general allowance would let a
// dead provider hold a call for most of an hour. Cap those attempts well below it.
const MAX_TIMEOUT_RETRIES = 3
```

Think about the user experience behind each:

- **You closed your laptop and moved to another room** (network unreachable). The agent should
  patiently wait for the network to come back, up to an hour, rather than fail the task.
- **The provider is accepting connections but never answering** (timeouts). Each attempt
  already burned minutes, so only retry a few times.

### When retrying costs money

One more distinction from opencode. Some calls are **billed even if they fail partway**. For
those "one-shot" generations it retries only when it's sure the provider never ran the
request:

```ts
// opencode — packages/core/src/model-retry.ts (trimmed)
// One-shot generations (stateless text, images, decisions) can be billed per attempt, so they retry only failures
// the provider never ran, a few times, with the same backoff and retry-after handling.
const ONE_SHOT_RETRIES = 3

const notRun = (error: AIError) => {
  if (error.retryHint !== undefined) return error.retryHint
  const reason = error.reason
  if (reason._tag === "RateLimit") return true
  if (reason._tag === "ProviderInternal") return reason.http?.status === 503 || reason.http?.status === 529
  if (reason._tag === "Transport")
    return reason.delivery === "not-sent" || (reason.code !== undefined && NOT_SENT_CODES.has(reason.code))
  return false
}
```

"Rate limited", "overloaded", "connection refused before sending": all of these mean the
provider never did the work, so retrying won't double-charge.

### A teaching implementation

Here's a compact retry wrapper for our Python loop, combining these ideas. It's our own code,
not from the repos:

```python
import random, time
import anthropic

RETRYABLE_STATUS = {408, 429, 500, 502, 503, 504, 529}

def call_with_retry(make_request, max_attempts=6, base=2.0, cap=30.0):
    for attempt in range(1, max_attempts + 1):
        try:
            return make_request()
        except anthropic.APIStatusError as e:
            if e.status_code not in RETRYABLE_STATUS or attempt == max_attempts:
                raise                                   # not retryable, or out of attempts
            retry_after = e.response.headers.get("retry-after")
            delay = min(cap, base * 2 ** (attempt - 1))
            if retry_after and retry_after.isdigit():
                delay = max(delay, min(float(retry_after), 900))   # respect it, but cap at 15 min
        except anthropic.APIConnectionError:
            if attempt == max_attempts:
                raise
            delay = min(cap, base * 2 ** (attempt - 1))
        delay += random.uniform(0, delay * 0.5)         # jitter
        print(f"[retrying in {delay:.1f}s, attempt {attempt}/{max_attempts}]")
        time.sleep(delay)
```

(The official SDKs already retry some errors by default, with a small attempt count. Harnesses
usually configure or wrap that, so they control the policy and can show retries in the UI.)

### Make retries visible

A silent 84-second retry looks exactly like a hang. opencode publishes a **retry-scheduled
event** with the attempt number and the time of the next try, so the UI can show "Provider
overloaded, retrying in 8s (attempt 3)":

```ts
// opencode — packages/core/src/session/runner/retry.ts (trimmed)
yield* bus.publish(SessionEvent.RetryScheduled, {
  sessionID,
  assistantMessageID: input.assistantMessageID,
  attempt: input.decision.attempt,
  at: scheduled + input.decision.delay,
  error: input.error,
})
```

It also passes each retry decision through a **plugin hook**, so users can override the
policy (say, never retry on a particular provider). Extensibility appears even in error
handling (Module 7).

---

## Part 3: The model's mistakes

A different family of failure: the API call succeeded, but **what the model produced is
unusable**. These are not retried at the HTTP level. They're handled in the loop, and usually
**fed back to the model** so it can fix them (chapter 1.3).

| Mistake | Typical handling |
|---|---|
| Unknown tool name | Error result listing real tool names (omp suggests the closest match). Cap strikes. |
| Arguments aren't valid JSON | Silently re-sample first (often a glitch); then error result; then stop. |
| Arguments fail schema validation | Error result naming the bad field and the expected type. |
| Truncated tool call (`max_tokens`) | Don't run. Placeholder result; ask for smaller pieces. |
| Empty response | Re-sample, or nudge the model. |

Chapter 2.2 showed hermes's escalation for bad JSON (retry silently → error result → stop). One
more hermes detail is worth seeing, about **mixed batches**: when the model calls three tools and
only one has an invalid name, what do you do with the other two?

```python
# hermes — agent/turn_tool_validation.py (trimmed)
invalid_tool_calls = [tc.function.name for tc in tool_calls if tc.function.name not in valid_names]
# Mixed batch: error-result ONLY the invalid calls and run the valid
# ones; voiding the turn discards real work. Strikes advance only when a
# turn has NO valid call, so a degenerate model still halts at 3.
_mixed_invalid_batch = bool(invalid_tool_calls) and any(
    tc.function.name in valid_names for tc in tool_calls
)
```

"Voiding the turn discards real work." The two valid calls are run, and only the bad one gets
an error result. And the strike counter (which eventually halts the run) only advances when
*every* call is bad. A model that's mostly working is never stopped for a single slip.

---

## Part 4: Tool failures must never crash the loop

The last family: the tool itself fails. The file doesn't exist, the command exits non-zero,
the network fetch times out, or the tool has a bug and throws an exception.

The rule, from 2.1, bears repeating: **a tool failure is a tool result, never a crash.** omp's
executor wraps every tool execution and converts any exception into an error result the model
can read:

```ts
// omp — packages/agent/src/agent-loop.ts, inside runTool (trimmed)
try {
	if (!tool) {
		throw new Error(formatToolNotFoundMessage(toolCall.name, tools, suggestFallbackToolNames?.()));
	}
	// ... validation, permission block, argument transforms ...
	rawResult = await tool.execute(toolCall.id, executionArgs, record.signal, onUpdate, toolContext);
	completedToolExecution = true;
	const coerced = coerceToolResult(rawResult);
	result = coerced.result;
	if (coerced.malformed || result.isError) isError = true;
} catch (e) {
	caughtError = e;
	result = {
		content: [{ type: "text", text: e instanceof Error ? e.message : String(e) }],
		details: {},
	};
	isError = true;
}
```

Notice three layers of protection:

1. **Missing tool** → thrown as an error with suggestions, then caught like any other failure.
2. **Tool throws** → caught; the message becomes the result text; `isError = true`.
3. **Tool returns garbage** → `coerceToolResult` normalizes it. Tools can come from plugins or
   extensions written by anyone, and a malformed result saved into the session would corrupt
   it. omp applies the same normalization again after the user's `afterToolCall` hook runs,
   with a comment explaining why:

```ts
// Re-normalize the post-hook result: `afterToolCall` is untyped user/extension
// code and may return malformed `content` (non-array / invalid blocks), which
// would otherwise be persisted verbatim and corrupt the session — the same
// hazard `coerceToolResult` guards on the execute path.
```

**Treat every boundary where outside code enters your harness (tools, plugins, hooks) as a
place where garbage can arrive.** Validate there.

### "Failure" isn't always failure

One more nuance. A `bash` tool running `npm test` that exits with code 1 is not a *tool*
failure. The tool worked perfectly; the *tests* failed, and that's exactly the information the
model needs. Whether to set `is_error` here is a design choice, but the content must include
the exit code and output either way. Hermes formalizes this distinction in its guardrails (the
`FAILURE_TOLERANT_TOOL_NAMES` from chapter 2.2): for tools like `terminal`, a failing result is
"normal work output (red test run, empty grep, page timeout)", not evidence the agent is stuck.

---

## Part 5: Putting it together

Here's the full decision tree, in the order a well-built harness evaluates it:

```
model call failed?
├── user cancelled? ───────────────────────► stop cleanly (2.2)
├── context too long? ─────────────────────► compact, retry (once)
├── quota / billing? ──────────────────────► rotate credential or stop with a clear message
├── auth? ─────────────────────────────────► refresh once; else stop with a clear message
├── content refused? ──────────────────────► stop; don't retry unchanged
├── transient (408/429/5xx/network)?
│     ├── output already shown? ───────────► mark partial attempt, retry fresh (1.4)
│     └── no output yet? ──────────────────► backoff + jitter, retry silently-but-visibly
└── anything else ─────────────────────────► stop with a clear message

model call succeeded but output unusable?
├── unknown tool / bad JSON / bad args ────► error results to model (maybe silent re-sample first), cap strikes
└── truncated tool call ───────────────────► don't run; placeholder; ask for smaller steps

tool failed?
└── always ────────────────────────────────► error result to model, with useful detail. Never crash.
```

---

## Key takeaways

1. **Classify, then act.** Map each failure to a strategy: retry later, change and retry,
   switch credential/model, feed back to the model, or stop.
2. **Retry 408, 429, and 5xx; don't retry other 4xx.** Respect explicit server signals
   (`x-should-retry`, `Retry-After`), but cap them.
3. **Exponential backoff + cap + jitter.** Know your worst-case total wait, and use different
   budgets for different failures (network down vs timeouts).
4. **Don't retry what's deterministic**: content refusals, malformed requests, context overflow
   (compact instead).
5. **Model mistakes go back to the model**, with escalation and strike caps. Don't void a whole
   batch for one bad call.
6. **Tool failures become tool results.** Wrap every execution, and normalize anything that
   comes from outside code.
7. **Make retries visible.** A silent wait looks like a hang.

---

## Check your understanding

1. You get HTTP 400 with the message "prompt is too long". Should you retry with backoff? What
   should you do?
2. Why does opencode cap a provider's `Retry-After` at 15 minutes instead of always obeying it?
3. Why does hermes's backoff add *random* jitter instead of a fixed extra delay?
4. The model calls `read_file`, `read_fil`, and `grep` in one response. What should each of the
   three results be?

<details>
<summary>Answers</summary>

1. No, the same request will fail identically. It's context overflow: compact (summarize or
   trim history) and retry once with the smaller request.
2. A buggy or hostile server could request an absurd delay (hours or days), stalling the agent
   indefinitely. Capping keeps the worst case bounded.
3. So clients that failed at the same moment don't all retry at the same moment again
   (thundering herd). Randomness spreads them out.
4. `read_file` and `grep` run normally and return real results. `read_fil` gets an error
   result like "Unknown tool 'read_fil'. Did you mean read_file?" The batch isn't voided.

</details>

---

**Next:** [2.4 — Parallel tool calls](./04-parallel-tool-calls.md). When the model asks for five
things at once: what can safely run together?
