# 2.1 — The Minimal Loop

> **Module 2 · The agent loop**
> Reading time: ~25 minutes
> You'll learn: how to build the agent loop step by step from a single API call, why it
> has the shape it has, and how that shape appears inside omp's 4,000-line production
> loop once you know where to look.

---

## The loop in one sentence

> **Call the model. If it asked for tools, run them, append the results, and call it again.
> Otherwise, stop.**

That sentence is the agent. Everything in Module 2 is either building that sentence or
handling the ways it goes wrong. We'll build it in four stages, each fixing a shortcoming of
the last, and then find the same structure inside omp.

All code in Part 1 is our own teaching code in Python, using the Anthropic SDK. It runs, but it
is deliberately minimal.

---

## Part 1: Building it up

### Stage 0: one call, no tools

```python
import anthropic
client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=4096,
    messages=[{"role": "user", "content": "How many lines are in main.py?"}],
)
print(response.content[0].text)
# "I don't have access to your file system, but you can run `wc -l main.py`..."
```

The model can't see your files. It can only tell you what *you* should do. To act, it needs
tools.

### Stage 1: one tool, one round-trip

We add a tool and handle *one* tool call by hand:

```python
import subprocess, json

TOOLS = [{
    "name": "bash",
    "description": "Run a shell command and return its stdout and stderr.",
    "input_schema": {
        "type": "object",
        "properties": {"command": {"type": "string", "description": "The command to run"}},
        "required": ["command"],
    },
}]

def run_bash(command: str) -> str:
    p = subprocess.run(command, shell=True, capture_output=True, text=True, timeout=60)
    return (p.stdout + p.stderr)[-10_000:]          # keep the last 10K chars

messages = [{"role": "user", "content": "How many lines are in main.py?"}]

r = client.messages.create(model="claude-sonnet-5-5", max_tokens=4096, tools=TOOLS, messages=messages)

if r.stop_reason == "tool_use":
    messages.append({"role": "assistant", "content": r.content})
    results = []
    for block in r.content:
        if block.type == "tool_use":
            output = run_bash(block.input["command"])
            results.append({"type": "tool_result", "tool_use_id": block.id, "content": output})
    messages.append({"role": "user", "content": results})
    r = client.messages.create(model="claude-sonnet-5-5", max_tokens=4096, tools=TOOLS, messages=messages)

print(r.content[-1].text)   # "main.py has 42 lines."
```

This works for the question we asked. But what if answering needs *two* tool calls, say
first `ls` to find the file, then `wc -l`? Our code handles exactly one round-trip. We need to
keep going **until the model says it's done**.

### Stage 2: the loop

Replace the `if` with a `while`:

```python
def agent(user_message: str) -> str:
    messages = [{"role": "user", "content": user_message}]

    while True:
        r = client.messages.create(
            model="claude-sonnet-5-5", max_tokens=4096, tools=TOOLS, messages=messages,
        )
        messages.append({"role": "assistant", "content": r.content})

        if r.stop_reason != "tool_use":
            # The model is done (end_turn) or something else happened. Return its text.
            return "".join(b.text for b in r.content if b.type == "text")

        results = []
        for block in r.content:
            if block.type == "tool_use":
                output = run_bash(block.input["command"])
                results.append({"type": "tool_result", "tool_use_id": block.id, "content": output})
        messages.append({"role": "user", "content": results})
```

**This is an agent.** Give it "find the biggest Python file in this repo and tell me what it
does" and it will list files, check sizes, read the winner, and summarize, deciding each step
itself. About 30 lines.

Let's name the parts, because these names recur in every harness:

| Name | In our code | Meaning |
|---|---|---|
| **Turn** (or **step**) | one pass through the `while` body | One model call, plus running whatever tools it asked for |
| **Transcript** / **context** | `messages` | The full history sent on every call |
| **Tool dispatch** | the `for block in r.content` loop | Finding and running the requested tools |
| **Termination condition** | `stop_reason != "tool_use"` | When the loop exits |

(Terminology warning: harnesses disagree on "turn" vs "step". opencode's contributor guide
insists that one model call is a **step**, and reserves **turn** for everything from the user's
prompt until the agent goes idle. omp uses `turn_start`/`turn_end` events per model call. In
this book, a **step** is one model call plus its tools, and a **run** is everything the agent
does in response to one user message.)

### Stage 3: multiple tools and a dispatcher

Real agents have many tools. Hard-coding `run_bash` doesn't scale, so we add a **registry**:
a map from tool name to definition and handler.

```python
from pathlib import Path

def read_file(path: str) -> str:
    lines = Path(path).read_text().splitlines()
    return "\n".join(f"{i+1}|{line}" for i, line in enumerate(lines[:2000]))

def write_file(path: str, content: str) -> str:
    Path(path).write_text(content)
    return f"Wrote {len(content)} characters to {path}"

# Each "schema" is {"description": ..., "input_schema": ...} as in Stage 1 (elided for space).
REGISTRY = {
    "bash":       {"handler": lambda a: run_bash(a["command"]),           "schema": {...}},
    "read_file":  {"handler": lambda a: read_file(a["path"]),             "schema": {...}},
    "write_file": {"handler": lambda a: write_file(a["path"], a["content"]), "schema": {...}},
}
TOOLS = [{"name": n, **spec["schema"]} for n, spec in REGISTRY.items()]

def dispatch(block) -> dict:
    """Run one tool call and return a tool_result block. Never raises."""
    spec = REGISTRY.get(block.name)
    if spec is None:
        return {"type": "tool_result", "tool_use_id": block.id, "is_error": True,
                "content": f"Unknown tool '{block.name}'. Available: {', '.join(REGISTRY)}"}
    try:
        output = spec["handler"](block.input)
        return {"type": "tool_result", "tool_use_id": block.id, "content": output}
    except Exception as e:
        return {"type": "tool_result", "tool_use_id": block.id, "is_error": True,
                "content": f"{type(e).__name__}: {e}"}
```

Two important properties of `dispatch`:

1. **It never raises.** Every failure becomes an error `tool_result` the model can read and
   react to (chapter 1.3, Part 4). An exception escaping here would crash the loop and break
   the pairing rule.
2. **Unknown tools get a helpful message**, listing what's available.

The loop body becomes:

```python
results = [dispatch(b) for b in r.content if b.type == "tool_use"]
messages.append({"role": "user", "content": results})
```

### Stage 4: the missing guard rails

Our loop now works, but it has holes that production harnesses spend thousands of lines
closing. The rest of Module 2 is about them, so here's the preview:

| Hole | Example | Chapter |
|---|---|---|
| **Never stops** | Model keeps calling tools forever (a "doom loop") | 2.2 |
| **Can't be interrupted** | User presses Ctrl+C mid-command; the transcript is left half-paired | 2.2 |
| **Truncation** | `stop_reason == "max_tokens"` with a half-written tool call; we'd return garbage | 2.2 |
| **API errors** | 429 rate limit or 529 overloaded crashes the whole session | 2.3 |
| **Bad tool calls** | Malformed JSON arguments, wrong argument types | 2.3 |
| **Sequential only** | Five independent file reads run one after another | 2.4 |
| **User can't steer** | User types "actually, use pnpm" while the agent works; it's ignored until the end | 2.5 |
| **Silent** | Nothing streams; no UI events | 1.4 / 8.2 |

Here's a slightly hardened version that closes the cheapest holes. Keep it in mind as the
"reference shape" for the rest of the module:

```python
MAX_STEPS = 50

def agent(user_message: str, messages: list | None = None) -> str:
    messages = messages if messages is not None else []
    messages.append({"role": "user", "content": user_message})

    for step in range(MAX_STEPS):
        r = client.messages.create(
            model="claude-sonnet-5-5", max_tokens=8192, tools=TOOLS, messages=messages,
        )
        messages.append({"role": "assistant", "content": r.content})
        tool_calls = [b for b in r.content if b.type == "tool_use"]

        if r.stop_reason == "max_tokens":
            # Truncated. Any trailing tool call may have incomplete arguments, so don't run it.
            # Pair every call with a placeholder so the transcript stays valid, then continue.
            if tool_calls:
                messages.append({"role": "user", "content": [
                    {"type": "tool_result", "tool_use_id": b.id, "is_error": True,
                     "content": "Not executed: your response hit the output limit. Retry in smaller pieces."}
                    for b in tool_calls]})
                continue
            return text_of(r) + "\n[truncated]"

        if not tool_calls:
            return text_of(r)                         # end_turn: done

        messages.append({"role": "user", "content": [dispatch(b) for b in tool_calls]})

    return "[stopped: step limit reached]"

def text_of(r) -> str:
    return "".join(b.text for b in r.content if b.type == "text")
```

Notice the decision we made for truncation: **pair the calls with placeholder results and keep
going**, telling the model why. Keep that in mind. omp makes the same decision, as you'll see
in Part 3.

---

## Part 2: Why the loop has this shape

It's worth pausing on *why* the loop looks like this, because each element maps to a fact from
Module 1:

- **Re-send everything each step** → because the model is stateless (1.1).
- **Append the assistant message verbatim** → because the provider checks the pairing and
  thinking signatures (1.2, 1.3).
- **Branch on `stop_reason`** → because it's the only reliable signal of what the model wants
  next (1.2).
- **Tool results go in a `user` message** → that's the protocol (1.3).
- **Never raise out of dispatch** → because errors are information for the model (1.3).

Also note what the loop *doesn't* contain: there's no planner, no "agent brain", no explicit
reasoning step. **The model is the planner.** It decides which tool to call next based on
what's in the transcript. The harness is deliberately "dumb" about strategy and "smart" about
mechanics. That division of labor is the central idea of modern agent design. Early agent
frameworks put lots of planning logic in code; it turned out models plan better than
hand-written state machines, as long as the harness gives them good tools and good context.

---

## Part 3: Finding the minimal loop inside omp

Now let's look at a production loop. omp's `runLoopBody` function in
`packages/agent/src/agent-loop.ts` is about 730 lines long, and the file around it is over
4,000. It handles pause/resume, deadlines, steering messages, provider-specific recovery,
telemetry, and more.

But underneath, it's our Stage 4 loop. Here's its skeleton, with everything except the core
shape removed. The structure and names are real; `// …` marks where large sections were cut:

```ts
// omp — packages/agent/src/agent-loop.ts, runLoopBody (skeleton; heavily trimmed)

// Outer loop: continues when queued follow-up messages arrive after agent would stop
while (true) {
	let hasMoreToolCalls = true;

	// Inner loop: process tool calls and steering messages
	while (hasMoreToolCalls || pendingMessages.length > 0) {
		// … deadline check, pause gate, inject any pending (steering) messages …

		// Stream assistant response
		message = await streamAssistantResponse(currentContext, config, signal, stream, /* … */);

		if (message.stopReason === "error" || message.stopReason === "aborted") {
			// Create placeholder tool results for any tool calls in the aborted message
			// This maintains the tool_use/tool_result pairing that the API requires
			// …
			return;
		}

		const toolCalls = message.content.filter(c => c.type === "toolCall" /* … */);
		const runnableStop = message.stopReason === "toolUse" || message.stopReason === "stop";
		hasMoreToolCalls = runnableStop && toolCalls.length > 0;

		if (/* … a "soft tool requirement" is unmet … */) {
			// …
		} else if (hasMoreToolCalls) {
			const executionResult = await executeToolCalls(currentContext, message, signal, stream, config, /* … */);
			for (const result of executionResult.toolResults) {
				currentContext.messages.push(result);
				newMessages.push(result);
			}
		} else if (toolCalls.length > 0) {
			// Turn ended on a non-runnable reason (`length` truncation) or deadline was exceeded
			// but left toolCall blocks behind. pair each with a placeholder result.
			// …
			if (message.stopReason === "length" && toolResults.length > 0 && !deadlinePassed) {
				hasMoreToolCalls = true;
			}
		}

		// … emit turn_end, then check for steering messages the user typed meanwhile …
	}

	// Agent would stop here. Drain non-interrupting asides + follow-up messages.
	// … if there are queued follow-ups, set them as pending and `continue` …

	// No more messages, exit
	break;
}
```

Map it against our Python:

| Our Stage 4 loop | omp |
|---|---|
| `for step in range(MAX_STEPS)` | inner `while (hasMoreToolCalls \|\| pendingMessages.length > 0)` |
| `client.messages.create(...)` | `streamAssistantResponse(...)` (streaming, chapter 1.4) |
| `tool_calls = [b for b in r.content if ...]` | `const toolCalls = message.content.filter(...)` |
| `if not tool_calls: return` | `hasMoreToolCalls = runnableStop && toolCalls.length > 0` (loop condition goes false) |
| `[dispatch(b) for b in tool_calls]` | `executeToolCalls(...)` |
| `messages.append(results)` | `currentContext.messages.push(result)` |
| `max_tokens` → placeholders + `continue` | `length` → placeholder results + `hasMoreToolCalls = true` |

Same shape. Three differences are worth understanding now, because they're the "why" behind
the extra complexity.

### Difference 1: two nested loops

Our loop has one level. omp has two:

- The **inner loop** is our loop: model → tools → model → … until the model stops calling
  tools.
- The **outer loop** exists because the user (or another part of the system) may have queued
  messages while the agent was working. When the inner loop would stop, omp checks for those
  queued **follow-up messages**. If there are any, it feeds them in and goes around again
  instead of going idle.

You can see the decision at the bottom of the outer loop:

```ts
// omp — agent-loop.ts (trimmed)
const followUpMessages = signal?.aborted ? [] : (await config.getFollowUpMessages?.(signal)) || [];
if (lateSteering.length > 0 || asideMessages.length > 0 || followUpMessages.length > 0) {
	// Set as pending so the inner loop processes them before stopping.
	pendingMessages = [...lateSteering, ...asideMessages, ...followUpMessages];
	continue;
}

// No more messages, exit
break;
```

This is how Claude Code-style harnesses let you type the next instruction while the agent is
still busy. Chapter 2.5 compares how each harness handles mid-run input.

### Difference 2: `stop` counts as runnable, too

Look at this line again:

```ts
const runnableStop = message.stopReason === "toolUse" || message.stopReason === "stop";
```

In our Python, we ran tools only on `tool_use`. omp also runs them when the stop reason is
`stop` (its name for `end_turn`) **if the message contains tool calls**. Why? The comment in
the source explains, trimmed:

```ts
// Run tools whenever the turn carries tool_use blocks AND was not truncated.
// `stop_reason` is provider metadata that never goes back on the wire, so it
// does not gate continuation validity: replaying a tool_use turn with the
// tool_results appended is accepted whether the turn ended on `tool_use` or
// `end_turn` (adaptive/interleaved-thinking Opus routinely emits tool calls
// under `end_turn`; verified against the live Anthropic API). [...]
// `length` (max_tokens) is the one reason we must NOT run [...]
```

This is a lesson learned in production: some models sometimes emit tool calls but report
`end_turn`. If you only check `stop_reason == "tool_use"`, you silently drop those calls and
the agent "forgets" what it was doing. omp's rule is more robust: **look at the content, not
just the label.** That's the same lesson as hermes's truncation check in chapter 1.4. Our
Stage 4 loop already does it right, by accident: it checks `if not tool_calls`, not
`stop_reason`.

### Difference 3: results go to a context *and* a stream

```ts
currentContext.messages.push(result);   // the transcript sent to the model
newMessages.push(result);               // what this run produced (returned to the caller)
```

and elsewhere, constantly:

```ts
stream.push({ type: "turn_start" });
stream.push({ type: "message_start", message });
```

omp's loop doesn't print anything or touch the UI. It emits **events** onto a stream, and
other parts of the program (the TUI, the session store, telemetry) subscribe. This is a
critical design choice for any harness bigger than a script: **the loop produces events; it
doesn't know who's listening.** It's how the same loop powers a terminal UI, an RPC mode, and a
subagent with no UI at all. opencode does the same through its event bus (`bus.publish(...)`),
and you'll meet both again in chapter 2.5.

---

## Part 4: A quick look at the other two

To show the shape is universal, here are the cores of the other two loops. We'll study them
properly in chapter 2.5.

**hermes** (Python), trimmed to the loop skeleton:

```python
# hermes — agent/conversation_loop.py, _run_conversation_turn (trimmed)
while _prelude_action != "break" and (
    (s.api_call_count < agent.max_iterations and agent.iteration_budget.remaining > 0) or agent._budget_grace_call
):
    # ... prepare and assemble the request ...
    early_result = _run_api_retry_loop(agent, s)       # call the model, with retries
    if early_result is not None:
        return early_result
    # ...
    _v = _run_phase(
        run_tool_round if s.assistant_message.tool_calls else finish_text_response, agent, s
    )
    if _v.action == "return":
        return _v.result
    if _v.action == "break":
        break
    if _v.action == "continue":
        continue
```

The key line: `run_tool_round if s.assistant_message.tool_calls else finish_text_response`. If
the message has tool calls, run them and loop again; otherwise finish. It's exactly our
`if not tool_calls: return`, and again it checks the **content**, not the stop reason. The loop
condition is a step cap (`max_iterations`) plus a budget.

**opencode** (TypeScript, Effect), trimmed:

```ts
// opencode — packages/core/src/session/runner/llm.ts (trimmed)
while (true) {
  const loaded = /* reload context from the database */
  // ... compaction check, build request ...
  const outcome = yield* steps.attempt({ /* one model call + its tools */ })
  const completed = yield* SessionStep.Outcome.$match(outcome, {
    Completed: (outcome) => /* ... */ outcome.needsContinuation,
    Retry:     (outcome) => /* wait, then loop */,
    // ... OutputLimit, Compacted, RecoverFull ...
  })
  if (completed !== undefined) return completed
}
```

And `needsContinuation` is computed from the tools actually called:

```ts
// opencode — packages/core/src/session/runner/publish-llm-event.ts
needsContinuation: Iterable.some(
  tools.values(),
  (tool) => !tool.providerExecuted && (tool.called || tool.settled),
),
```

"Continue if any local tool was called." Same rule, third time.

---

## Key takeaways

1. The agent loop is: **call → if tool calls, run them and append results → repeat; else
   stop.** About 30 lines in its minimal form.
2. A **dispatcher** maps tool names to handlers and **never raises**. Every failure becomes a
   tool result.
3. **The model is the planner; the harness handles mechanics.** There's no strategy logic in
   the loop.
4. **Decide "continue?" from the content (are there tool calls?), not only from the stop
   reason.** All three harnesses do this, and omp documents why.
5. Production loops add: **an outer loop for queued user messages** (omp), **events instead of
   printing**, placeholder results for every non-executed call, and many guard rails covered
   in the next chapters.

---

## Check your understanding

1. In our Stage 2 loop, what happens if the model's response contains a tool call but
   `stop_reason` is `end_turn`? How does the Stage 4 loop behave differently?
2. Why must `dispatch` never raise an exception?
3. What is omp's outer loop for? What would a user notice if it didn't exist?
4. omp's loop pushes events onto a `stream` rather than printing. Name two different consumers
   that benefit from this.

<details>
<summary>Answers</summary>

1. Stage 2 returns immediately (it only checks `stop_reason != "tool_use"`), silently dropping
   the call. Stage 4 checks whether there are tool calls in the content, so it runs them.
2. An exception would escape the loop, crashing the run and leaving a `tool_use` without a
   `tool_result`, so the transcript can no longer be sent. Errors must become tool results the
   model can react to.
3. Handling messages queued while the agent was working (follow-ups, late steering). Without
   it, a message typed mid-run would sit unprocessed until the user prompted again.
4. Any two of: the terminal UI (render live), the session store (persist), telemetry/logging,
   an RPC/SDK client, a parent agent supervising a subagent.

</details>

---

**Next:** [2.2 — When to stop](./02-when-to-stop.md). Step limits, doom loops, cancellation,
and the many ways a run can end.
