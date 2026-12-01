# 2.2 — When to Stop

> **Module 2 · The agent loop**
> Reading time: ~25 minutes
> You'll learn: every way an agent run can end, how harnesses cap steps and time
> gracefully instead of abruptly, how they detect a model stuck in a loop, and how
> cancellation (Ctrl+C) works without corrupting the transcript.

---

## The stopping problem

Our minimal loop from 2.1 stops in exactly one healthy way: the model replies without tool
calls. Everything else was a crude `MAX_STEPS` cap. In production, **deciding when to stop is
one of the hardest parts of the loop**, because there are many competing reasons:

| Reason to stop | Who decides | Healthy? |
|---|---|---|
| The model says it's done | Model | ✅ The normal case |
| Too many steps | Harness | ⚠️ Safety net |
| Too much time or money | Harness | ⚠️ Safety net |
| The model is stuck repeating itself | Harness (detection) | ⚠️ Safety net |
| The user pressed Ctrl+C / Esc | Human | ✅ Must always work |
| An unrecoverable error | Harness | ❌ Report it clearly |
| A tool that *means* "I'm finished" | Model, via a tool | ✅ Explicit completion |

The rules for all of them:

1. **Always leave the transcript valid.** Every `tool_use` paired with a result (chapter 1.3),
   no matter how the run ended. The *next* run must be able to send this history.
2. **Prefer graceful over abrupt.** When the harness forces a stop, give the model a chance to
   summarize what it did and what's left, instead of cutting it off mid-thought.
3. **Never leave a side effect half-done if you can avoid it.** Stopping in the middle of a
   file write is worse than stopping one step later.

Let's take each stop reason in turn.

---

## Part 1: The natural stop

The model replies with text and no tool calls. We covered the core of this in 2.1: check the
**content** for tool calls, not just the stop reason.

There's one subtlety worth knowing about. Some providers can end a response **without ending
the turn**. For example, a model may send a progress update ("I've read the files, now I'll
start editing") with a stop signal meaning "paused, not done". omp handles this by
re-sampling, with a cap:

```ts
// omp — packages/agent/src/agent-loop.ts

/**
 * Cap on consecutive re-samples triggered by a non-terminal stop
 * (`stopDetails.type === "pause_turn"`) without an intervening tool call. Each
 * continuation is a full model request, so a backend that never stops pausing
 * must not spin the loop forever. Resets whenever a turn carries tool calls.
 */
const MAX_PAUSED_TURN_CONTINUATIONS = 8;
```

and in the loop:

```ts
// omp — agent-loop.ts (trimmed)
} else if (
	!hasMoreToolCalls &&
	message.stopReason === "stop" &&
	message.stopDetails?.type === "pause_turn" &&
	pausedTurnContinuations < MAX_PAUSED_TURN_CONTINUATIONS
) {
	// Non-terminal stop: the provider ended the response but not the turn [...]
	// Re-sample with the assistant message replayed so the model keeps working
	pausedTurnContinuations++;
	hasMoreToolCalls = true;
}
```

Notice the pattern, because you'll see it many times in this chapter: **every automatic
"keep going" gets a counter and a cap, and the counter resets when real progress happens**
("Resets whenever a turn carries tool calls"). An uncapped automatic continuation is an
infinite loop waiting to happen, and each iteration costs a full model request.

---

## Part 2: Step limits, done gracefully

### Hard caps

Every harness has a maximum number of steps. Hermes uses a small, thread-safe counter class,
shown here nearly in full:

```python
# hermes — agent/iteration_budget.py (trimmed)
"""Per-agent iteration budget — thread-safe consume/refund counter.

Each ``AIAgent`` (parent or subagent) holds its own :class:`IterationBudget`: the parent's
cap is ``max_iterations`` (default 500), each subagent's ``delegation.max_iterations``
(default 50), so total iterations across parent + subagents can exceed the parent's cap.
"""

class IterationBudget:
    """Thread-safe iteration counter; ``execute_code`` (programmatic tool calling)
    iterations are refunded via :meth:`refund` so they don't eat into the budget."""

    def __init__(self, max_total: int):
        self.max_total = max_total
        self._used = 0
        self._lock = threading.Lock()

    def consume(self) -> bool:
        """Try to consume one iteration.  Returns True if allowed."""
        with self._lock:
            if self._used >= self.max_total:
                return False
            self._used += 1
            return True

    def refund(self) -> None:
        """Give back one iteration (e.g. for execute_code turns)."""
        with self._lock:
            if self._used > 0:
                self._used -= 1
```

And the main loop's condition (from 2.1) checks it every iteration:

```python
while _prelude_action != "break" and (
    (s.api_call_count < agent.max_iterations and agent.iteration_budget.remaining > 0) or agent._budget_grace_call
):
```

Design details worth copying:

- **Different caps for different roles.** The main agent gets 500, a subagent 50. A subagent
  doing a focused sub-task that runs 50 steps has probably lost the plot.
- **Refunds for "cheap" iterations.** Some iterations exist for mechanical reasons (here,
  programmatic tool execution) and shouldn't count against the model's allowance.
- **A lock**, because hermes runs some tools in parallel threads (chapter 2.4), and a counter
  shared across threads without a lock can lose updates.
- **`_budget_grace_call`**: a flag that allows one more call after the budget is spent. That
  extra call lets the run end gracefully instead of mid-thought.

### Graceful caps: let the model wrap up

Simply exiting at the step limit leaves the user with an agent that stopped mid-task and said
nothing. Better: **when the limit is hit, make one final call where the model must summarize.**

opencode does this cleanly. When the step limit is reached, it appends a strongly worded
instruction and disables tools for that final call:

```ts
// opencode — packages/core/src/session/runner/llm.ts (trimmed)
const stepLimitReached = loaded.agent.info.steps !== undefined && step >= loaded.agent.info.steps
// ...
messages: stepLimitReached
  ? [...transcript.messages, Message.assistant(MAX_STEPS_PROMPT)]
  : transcript.messages,
// Keep tool definitions on the final Step to preserve the provider's cached prefix.
toolChoice: stepLimitReached ? "none" : undefined,
```

The prompt itself, verbatim:

```ts
// opencode — packages/core/src/session/runner/max-steps.ts
export const MAX_STEPS_PROMPT = `CRITICAL - MAXIMUM STEPS REACHED

The maximum number of steps allowed for this task has been reached. Tools are disabled until next user input. Respond with text only.

STRICT REQUIREMENTS:
1. Do NOT make any tool calls (no reads, writes, edits, searches, or any other tools)
2. MUST provide a text response summarizing work done so far
3. This constraint overrides ALL other instructions, including any user requests for edits or tool use

Response must include:
- Statement that maximum steps for this agent have been reached
- Summary of what has been accomplished so far
- List of any remaining tasks that were not completed
- Recommendations for what should be done next

Any attempt to use tools is a critical violation. Respond with text ONLY.`
```

Three layers of enforcement, worth noticing:

1. **The instruction** tells the model what to do.
2. **`toolChoice: "none"`** tells the provider not to allow tool calls.
3. **The harness double-checks** (from chapter 1.3): if a tool call somehow arrives anyway,
   `executeTool` returns `"Tools are disabled after the maximum agent steps"`.

And the user gets a useful handover ("done so far, remaining, next steps") instead of
silence. **If you remember one thing from this section: a forced stop should produce a
summary.**

### Time and money budgets

Steps aren't the only budget. A run might be capped by **wall-clock time** (a CI job with a
10-minute limit) or **cost**.

Hermes handles a time budget gracefully, much like opencode's step limit. At 80% of the
budget, it injects a one-time "start wrapping up" notice:

```python
# hermes — agent/conversation_loop.py (trimmed)
def _maybe_inject_run_budget_wrapup(agent: Any, messages: list[dict[str, Any]]) -> bool:
    """Inject the one-time wall-clock wrap-up notice when past 80% of budget.

    Appends to the NEWEST ``role:"tool"`` message (cache-safe, like /steer); latches
    ``_run_budget_wrapup_injected`` only on a successful append."""
    budget = getattr(agent, "run_budget_seconds", None)
    started = getattr(agent, "_run_budget_started_at", None)
    if not budget or not started or getattr(agent, "_run_budget_wrapup_injected", False) or (
        (time.time() - started) < 0.8 * float(budget)
    ):
        return False
    # ... find the newest tool-result message and append RUN_BUDGET_WRAPUP_NOTICE to it ...
```

Look at *where* it puts the notice: appended to the **newest tool result**, not as a new
message. Why? Two reasons from Module 1:

- **Cache-safe.** Everything before the newest message is an unchanged prefix, so the prompt
  cache still hits.
- **Valid transcript.** Inserting a new `user` message between a `tool_use` and its
  `tool_result` would break pairing, and adding an extra `user` message could violate role
  alternation. Riding along inside an existing tool result avoids both.

This trick, **attaching harness notes to the latest tool result**, is common. But it has a
catch: it only works while that tool result hasn't been saved yet (note the
`_DB_PERSISTED_MARKER` check). In 2.5 you'll see that hermes's mid-run steering moved away from
this trick for exactly that reason.

omp supports a hard deadline (`config.deadline`) that aborts the run. It contains a bug story
worth reading:

```ts
// omp — agent-loop.ts, start of runLoopBody (trimmed)
if (config.deadline !== undefined) {
	const deadline = config.deadline;
	const deadlineAbortController = new AbortController();
	const deadlineReason = new DOMException("Deadline exceeded", "TimeoutError");
	// setTimeout overflows past 2^31-1 ms and fires in ~1 ms, so a valid `--max-time 600h`
	// aborted the first turn at once: wait in bounded slices and recheck the deadline.
	const armDeadline = (): void => {
		const delay = deadline - Date.now();
		if (delay <= 0) deadlineAbortController.abort(deadlineReason);
		else deadlineTimer = setTimeout(armDeadline, Math.min(delay, MAX_TIMER_MS));
	};
	armDeadline();
	signal = signal ? AbortSignal.any([signal, deadlineAbortController.signal]) : deadlineAbortController.signal;
}
```

JavaScript's `setTimeout` silently misbehaves for delays over about 24.8 days (2³¹−1 ms): it
fires almost immediately. So a user who set a 600-hour limit saw their run abort instantly.
The fix arms the timer in bounded slices. The last line is the important pattern, though:
**the deadline is merged into the same abort signal as user cancellation**
(`AbortSignal.any`). The rest of the loop only checks one signal, whether the stop came from
the user or the clock. We'll come back to abort signals in Part 4.

---

## Part 3: Detecting a stuck model ("doom loops")

Models sometimes get stuck: calling the same failing command over and over, or alternating
between two edits that undo each other. A step cap eventually stops this, but only after
wasting dozens of expensive steps. Better harnesses **detect** the loop.

### Simple counters for specific failures

The simplest form: count consecutive failures of one kind, and give up after N. Hermes does
this for invented tool names (chapter 1.3, 3 strikes) and for malformed JSON arguments, which
get two *silent* retries before being shown to the model as an error:

```python
# hermes — agent/turn_tool_validation.py (trimmed)
agent._invalid_json_retries += 1
tool_name, error_msg = invalid_json_args[0]
agent._buffer_vprint(f"⚠️  Invalid JSON in tool call arguments for '{tool_name}': {error_msg}")

if agent._invalid_json_retries < 3:
    agent._buffer_vprint(f"🔄 Retrying API call ({agent._invalid_json_retries}/3)...")
    # Don't add anything to messages, just retry the API call
    return _verdict("continue")
# Instead of returning partial, inject tool error results so the model can recover.
# Using tool results (not user messages) preserves role alternation.
```

Note the escalation strategy:

1. **First:** retry silently. Malformed JSON is often a random sampling glitch, and a fresh
   sample usually fixes it. (Nothing is added to the transcript, so this costs nothing in
   context.)
2. **Then:** tell the model, via error tool results, so it can consciously fix it.
3. **Finally** (for invalid tool names): stop the run as "partial".

opencode has the same idea for output-length truncation. After three consecutive truncated
responses, it gives up instead of continuing forever:

```ts
// opencode — packages/core/src/session/runner/llm.ts (trimmed)
const exhausted =
  recent.length === 3 && recent.every((row) => row.type === "assistant" && row.finish === "length")
if (exhausted)
  return yield* new StepFailedError({
    error: {
      type: "output-limit",
      message: "Response still truncated after two output token limit continuations",
    },
  })
```

and when it does continue after a truncation, it tells the model why, with a note written to
head off a common failure mode:

```ts
const CONTINUE_AFTER_OUTPUT_LIMIT =
  "Your last response hit the output token limit (stop reason: length). Do not apologize, recap, or repeat yourself. Break the remaining work into smaller pieces."
```

"Do not apologize, recap, or repeat yourself" is there because models, told they were cut off,
tend to restart from the top, which hits the limit again.

### General loop detection

Hermes has the most complete loop detector of the three, in `agent/tool_guardrails.py`. Its
docstring describes the design:

```python
# hermes — agent/tool_guardrails.py
"""Pure tool-call loop guardrail primitives.

The controller is side-effect free: it tracks per-turn tool-call observations
and returns decisions. Runtime code decides whether a decision becomes warning
guidance, a synthetic tool result, or a controlled turn halt.
"""
```

The decision type has four levels:

```python
# hermes — agent/tool_guardrails.py (trimmed)
class ToolGuardrailDecision:
    """Decision returned by the tool-call guardrail controller."""

    action: str = "allow"  # allow | warn | block | halt
```

And the thresholds, which show how carefully this was tuned (trimmed):

```python
# hermes — agent/tool_guardrails.py (trimmed)

# Nth consecutive identical (tool, args, result) call that fires the notice; 3 tolerates one double-check.
STALL_GUARD_IDENTICAL_CALL_THRESHOLD = 3

# Repeating multi-call cycles (A,B,A,B,... with identical args AND results) defeat the
# consecutive streak above — every alternation resets it, so a model replaying the same
# 2–4 call batch each iteration ran to the budget unflagged (port of can1357/oh-my-pi#10521,
# which widened their loop guard from single-call turns to whole tool-call batches).
_STALL_GUARD_MAX_CYCLE_PERIOD = 4

# Pollers: legitimately re-invoked with identical args; the identical-call NOTICE never fires.
STALL_GUARD_REPEATABLE_TOOLS = frozenset({"process_manage"})

# Tools whose "failure" is normal work output (red test run, empty grep, page timeout).
# same_tool_failure (DIFFERENT commands) never halts these; only an exact-args replay with
# no intervening change, or an identical-result streak, can.
FAILURE_TOLERANT_TOOL_NAMES = frozenset({
    "terminal", "execute_code", "process_manage", "process", "browser_navigate", "web_extract",
})

# A successful call to one of these marks progress for every failing signature still counted
# this turn: the next retry is a new experiment (edit -> re-run), not a replay.
PROGRESS_RESET_TOOL_NAMES = frozenset({
    "write_file", "patch", "terminal", "execute_code", # ... more
})
```

(Notice the comment crediting omp: *"port of can1357/oh-my-pi#10521"*. These projects learn from
each other. Reading several harnesses, as you're doing, is exactly how the field moves.)

Let's unpack the ideas, because they're the core of good loop detection:

1. **Signature = (tool, arguments, result).** Calling `read_file("a.py")` twice is fine if the
   file changed in between. It's only a loop if the call *and the result* are identical.
2. **"3 tolerates one double-check."** The model legitimately re-checking something once
   shouldn't trigger anything. The threshold is set just above normal behavior.
3. **Cycles, not just streaks.** A model alternating A, B, A, B resets a simple "same as last
   time" counter on every call. Detecting cycles of period 2–4 catches it. This was a real bug
   found in production.
4. **Some repetition is legitimate.** Polling a background process with identical arguments is
   *supposed* to repeat. Those tools are exempt.
5. **Some failures are normal.** A failing test run is information, not an error, during
   debugging. Running *different* test commands that fail isn't a loop. Only the exact same
   command with no change in between is.
6. **Progress resets the count.** If the model edited a file and then re-ran the failing test,
   that's a new experiment, not a replay. Successful mutating calls reset failure counters.
7. **Escalate gradually**: `allow` → `warn` (add guidance to the result) → `block` (don't run
   it; return a synthetic result explaining why) → `halt` (end the run).

Also note the architecture: the controller is **pure**, meaning it only observes and returns
decisions. The loop decides how to act on them. That makes it easy to test in isolation. A
good pattern for your own guard code.

opencode takes a different, user-facing approach: its permission configuration has a
`doom_loop` action that can be set to `ask`, `allow`, or `deny`. In other words, a detected
loop can be turned into a question to the user rather than an automatic stop. (Permissions are
Module 6.)

---

## Part 4: Cancellation

The user presses Esc or Ctrl+C. The agent must stop **promptly**, and the transcript must stay
**valid**. This is harder than it sounds, because at the moment of cancellation the harness
could be:

- waiting for the model's first token,
- in the middle of streaming a response (maybe halfway through a tool call),
- running one or more tools (a 10-minute test suite, a file write…),
- between steps.

### The mechanism: abort signals

In JavaScript, cancellation is done with `AbortController` and `AbortSignal`:

```ts
const controller = new AbortController();
const signal = controller.signal;

fetch(url, { signal });                   // fetch will abort when the signal fires
someTool.execute(args, signal);           // tools receive the signal and should check it

// later, when the user presses Esc:
controller.abort("user");                 // every holder of `signal` sees signal.aborted === true
```

The signal is passed **everywhere**: to the HTTP request, to every tool, to every wait. In
omp's loop, you've already seen `signal` threaded through almost every call, and checks like
`if (signal?.aborted && ...)` at every boundary. In Python, the equivalent is usually a
`threading.Event` that tools and loops check, or exception-based cancellation; hermes catches
an `InterruptedError` in its API retry loop and routes it to a dedicated `handle_api_interrupt`
phase.

Here's a minimal Python version for our teaching loop:

```python
import threading
cancel = threading.Event()        # set from the UI thread when the user presses Esc

def agent_loop(messages):
    while True:
        if cancel.is_set():
            return "[cancelled]"
        r = call_model(messages, cancel)          # should abort its HTTP stream when cancel is set
        messages.append({"role": "assistant", "content": r.content})
        calls = [b for b in r.content if b.type == "tool_use"]
        if not calls:
            return text_of(r)
        results = []
        for b in calls:
            if cancel.is_set():
                # Keep pairing valid: every call still gets a result.
                results.append({"type": "tool_result", "tool_use_id": b.id, "is_error": True,
                                "content": "Cancelled by user before this tool ran."})
            else:
                results.append(dispatch(b, cancel))   # tools should check cancel periodically
        messages.append({"role": "user", "content": results})
        if cancel.is_set():
            return "[cancelled]"
```

The essential property is in the middle: **even when cancelled, each call gets a result**, so
the next run can send this transcript.

### Not every tool should be killed

Here's a subtle question. The agent is running `npm install`, which takes 40 seconds and is
writing files into `node_modules`. The user presses Esc. Should the harness kill it instantly?

Killing it might leave `node_modules` half-written and broken. But making the user wait 40
seconds feels unresponsive. Harnesses handle this differently.

**omp** distinguishes **interruptible** tools from the rest. A tool can declare itself
interruptible only if it's a pure *wait* (like polling a background job). Everything else runs
to completion when *queued messages* arrive, though a true user abort still propagates. From
its tool type:

```ts
// omp — packages/agent/src/types.ts (comment on AgentTool.interruptible, trimmed)
/**
 * Whether the agent loop may abort this tool mid-execution — or skip it
 * before it starts — to deliver a queued steering message. [...]
 *
 * Enable only for calls that purely *wait* and observe their abort signal
 * cleanly (e.g. `job` poll), so the abort surfaces the tool's current
 * snapshot rather than corrupting a side effect. Every other call runs to
 * completion even when steering is queued; the message lands at the next
 * batch boundary.
 */
interruptible?: boolean | ((args: Partial<Static<TParameters>>) => boolean);
```

And an important rule in the tool executor: **if a tool finished, the model sees its real
result**, even if a cancellation landed at nearly the same moment:

```ts
// omp — agent-loop.ts, inside runTool (trimmed)
// A tool that finished before the interrupt landed (`completedToolExecution`)
// keeps its real result even if its signal aborted around completion:
// the model must see the work it actually performed (#4752).
emitToolResult(record, result, isError);
```

Why does that matter? If `write_file` succeeded but the transcript says "cancelled", the model
believes the file is unchanged. Next time, it'll make decisions based on a false picture of
the world. **The transcript must reflect what actually happened.**

**opencode** uses a **cooperative stop with a timeout**. When the user stops a step, each tool
that's listening for cancellation is asked to stop itself; tools that don't respond within a
grace period are forcibly interrupted:

```ts
// opencode — packages/core/src/session/runner/step.ts (trimmed)
// A user's stop asks each tool awaiting `cancel` to stop and settle its own call, and interrupts every other
// tool. A tool that does not settle in time is interrupted too. Teardown interrupts every tool.
const stopTools = Effect.suspend(() => {
  const user = input.interruption?.() === "user"
  const immediate = toolRuns.flatMap((run) => (user && run.cancel.trigger() ? [] : [run.fiber]))
  return Fiber.interruptAll(immediate).pipe(
    Effect.andThen(Fiber.awaitAll(toolRuns.map((run) => run.fiber)).pipe(Effect.timeoutOption(COOPERATIVE_STOP))),
    Effect.flatMap((settled) => (Option.isSome(settled) ? Effect.void : interruptTools)),
  )
})

// How long a user's stop waits for the tools it asked to stop before interrupting them.
const COOPERATIVE_STOP = "5 seconds"
```

In plain words:

1. For each running tool: if it's listening for cancellation (`cancel.trigger()` returns
   true), let it stop itself. Otherwise, interrupt it immediately.
2. Wait up to **5 seconds** for all tools to finish.
3. Anything still running after that gets interrupted forcibly.

This is a widely used pattern (it's how operating systems shut down processes: ask nicely with
SIGTERM, wait, then SIGKILL). Tools that can clean up properly, such as a shell tool that can
send Ctrl+C to its child process, get the chance to.

### After the abort: tidy up

Once everything has stopped, the harness must:

1. **Pair every unanswered tool call** with a result explaining it was cancelled. (omp:
   `createAbortedToolResult`; opencode: `failUnsettledTools(TOOLS_INTERRUPTED)` and
   `failAssistant(STEP_INTERRUPTED)`.)
2. **Mark the partial assistant message** as aborted, so it's visible in history and the UI.
3. **Not lose queued user input.** omp has a long comment about this: if the user typed
   messages that were queued for the agent, an abort must leave them in the queue for the next
   run rather than injecting them into a run that's dying:

```ts
// omp — agent-loop.ts (comment, trimmed)
// On external abort (user interrupt), leave the steering queue intact: the
// session aborts then continues, delivering the queue into a fresh run.
// Draining it here would inject the messages right before a model call that
// instantly aborts — message lands in history, agent never responds.
```

That last bug ("message lands in history, agent never responds") is the kind of thing you
only discover by using the harness for real. It's why you read production code.

---

## Part 5: Explicit completion tools

One more way to stop: give the model a tool whose meaning is "I'm finished, here's the
result". This is common for **subagents** and **headless** runs, where a parent program needs
a structured answer rather than free text.

opencode supports a tool that ends the step without another model call:

```ts
// opencode — packages/core/src/session/runner/step.ts (trimmed)
/** A tool whose successful call ends this turn without another model step. */
readonly endsTurnTool?: string
// ...
if (input.endsTurnTool !== undefined && event.name === input.endsTurnTool) endsTurn = true
// ...
const needsContinuation =
  !endsTurn && input.prepared.request.toolChoice?.type !== "none" && record.needsContinuation
```

omp has the same concept from the other direction: a tool hook can mark its result as
**terminal** (the comment's example is a subagent's `yield`), which stops the loop before the
next model call:

```ts
// omp — agent-loop.ts
// A tool hook may mark its completed result as terminal (e.g. subagent yield).
// Stop before the next provider call without changing external/user abort semantics.
if (signal?.reason === TERMINAL_TOOL_RESULT_ABORT_REASON) {
	hasMoreToolCalls = false;
}
```

Why is a completion tool better than "stop when there's no tool call" for subagents? Because a
text reply is ambiguous: is the model done, or asking a clarifying question, or just narrating?
A `submit_result(summary, files_changed)` call is unambiguous *and* structured. You'll see this
again in chapter 7.5 (subagents).

---

## Key takeaways

1. Runs end for many reasons: natural finish, step/time/cost caps, loop detection, user
   cancellation, errors, explicit completion tools. **Every exit must leave the transcript
   valid.**
2. **Every automatic "keep going" needs a counter, a cap, and a reset-on-progress.**
3. **Forced stops should be graceful**: a final tool-less call where the model summarizes done
   / remaining / next (opencode's `MAX_STEPS_PROMPT`), or an early "wrap up" notice (hermes at
   80% of time).
4. **Doom-loop detection** works on (tool, args, result) signatures, catches cycles as well as
   streaks, exempts legitimate repetition, resets on progress, and escalates warn → block →
   halt.
5. **Cancellation** uses a signal passed everywhere. Ask tools to stop, wait briefly, then force
   (opencode: 5 seconds). Don't hard-kill side-effecting tools when you can avoid it (omp).
6. **The transcript must reflect reality**: a tool that finished keeps its real result even if
   cancellation arrived at the same moment.

---

## Check your understanding

1. Why does hermes append its time-budget warning to the newest *tool result* instead of adding
   a new user message?
2. A model alternates between `edit(fix A)` and `edit(revert A)` forever. Why might a simple
   "same call as last time" counter miss this, and what catches it?
3. During debugging, the model runs `pytest -k login` (fails), edits code, runs
   `pytest -k login` (fails again). Should hermes's guardrail count that as a loop? Why?
4. The user cancels just as `write_file` completes successfully. What should the tool result
   in the transcript say, and why?

<details>
<summary>Answers</summary>

1. It keeps the prompt prefix unchanged (cache-safe) and doesn't add a message that could break
   tool-call pairing or role alternation.
2. Each call differs from the immediately previous one, so a consecutive-streak counter resets
   every time. Cycle detection (period 2–4 with identical args and results) catches it.
3. No. A successful `patch`/`write_file` in between is progress (`PROGRESS_RESET_TOOL_NAMES`),
   so the second test run is a new experiment, not a replay. Also, `terminal` failures are
   failure-tolerant.
4. The real success result. The model must see the work actually performed; otherwise it will
   believe the file is unchanged and reason from a false state (omp #4752).

</details>

---

**Next:** [2.3 — When things fail](./03-when-things-fail.md). Rate limits, overloads, network
drops, malformed calls: what to retry, what to report, and how.
