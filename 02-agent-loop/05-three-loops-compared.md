# 2.5 — Three Loops Compared

> **Module 2 · The agent loop**
> Reading time: ~25 minutes
> You'll learn: how omp, opencode, and hermes each build the same agent loop with very
> different engineering choices (where state lives, how control flow is expressed, how
> events reach the UI, and how the user can talk to a running agent), plus what to borrow
> from each for your own harness.

---

## Same idea, three designs

You've now seen all three loops in pieces. This chapter puts them side by side. By the end you
should be able to answer the question every harness designer faces: *"Given what I care about,
how should my loop be built?"*

Here's the summary we'll unpack:

| | **omp** | **opencode** | **hermes** |
|---|---|---|---|
| Language | TypeScript (Bun) | TypeScript (Bun) with the Effect library | Python |
| Loop shape | Two nested `while` loops in one big function | Outer `while` over **steps**; each step is a separate `attempt` | One `while` over named **phases** that return verdicts |
| Source of truth during a run | In-memory context object | **The database**: reloaded before every step | In-memory state object, flushed to SQLite |
| Control-flow style | Boolean flags (`hasMoreToolCalls`) + early `return` | Tagged **outcomes** (`Completed`, `Retry`, `Compacted`, …) | **Verdicts** with `action`: `return` / `break` / `continue` |
| Talking to the UI | Pushes events onto an `EventStream` | Publishes durable events on a **bus** | Callbacks + status output |
| Tool scheduling | Per-tool `shared`/`exclusive` | Fork each call as it streams | Central path-aware planner |
| Mid-run user input | Steering / follow-up / aside **queues** | A durable **inbox**; prompts steer by default | `/steer` delivered after a tool batch |

---

## Part 1: Where does the state live?

This is the deepest difference, and it shapes everything else.

### omp: in memory, during the run

omp's loop works on an in-memory `currentContext` (the transcript plus tools) and pushes
everything onto it as the run proceeds:

```ts
// omp — agent-loop.ts (trimmed)
for (const result of executionResult.toolResults) {
	currentContext.messages.push(result);
	newMessages.push(result);
}
```

Persistence happens *outside* the loop: other components subscribe to the event stream and save
what they see. The loop itself doesn't know or care about storage. That keeps `packages/agent`
usable as a pure library: an SDK user can run the loop with no session store at all.

**Trade-off:** simple and fast inside the loop. But if the process crashes mid-step, anything
not yet persisted by a subscriber is lost, and recovery has to reconstruct the state. omp has
explicit machinery for this, such as re-running tool calls that were left unanswered:

```ts
// omp — agent-loop.ts (comment, trimmed)
// A trailing assistant message with unpaired tool calls: the harness
// stripped the failed/aborted results so this run re-executes the calls
// (AgentSession.retry's tool replay). Run them before the first model
// call; the loop then continues normally on the fresh results.
const resumeTail = unpairedToolCallTail(currentContext.messages);
```

### opencode: in the database, always

opencode treats the database as the only truth. Its step loop reloads the context at the top of
every iteration:

```ts
// opencode — packages/core/src/session/runner/llm.ts (trimmed)
while (true) {
  // Reuse boundary preparation once; retries refresh context without delivering more input.
  const loaded = initial ?? (yield* prepareContext(sessionID).pipe(Effect.flatMap(context.load)))
  // ...
}
```

And its contributor guide makes it a rule:

> Each step is one explicit `llm.stream` call that continues from reloaded history. Do not add
> an in-memory tool loop.

Everything is recorded as **events** (`SessionEvent.Step.Ended`, `SessionEvent.RetryScheduled`,
…). The current state of a session is whatever you get by replaying its events. This style is
called **event sourcing**. The guide even says how to keep the events small:

> Keep durable events minimal: record irreducible new facts and do not repeat state derivable
> by folding the ordered aggregate history.

**Trade-off:** extremely robust. A crash loses nothing, and a restarted server can resume a
session mid-task (opencode records a "write-ahead execution claim" so startup recovery knows
which sessions were running). Several clients can watch the same session. The cost is a
database round-trip per step and more complex code: every piece of in-flight state must be
expressible as events.

### hermes: in memory, flushed incrementally

Hermes keeps a per-turn state object (`_LoopState`) in memory and writes messages to its SQLite
session store as it goes (`agent._flush_messages_to_session_db(messages)` appears throughout).
It's between the other two: the run itself is in memory like omp, but persistence is woven into
the loop rather than delegated to subscribers. Part of why: hermes runs as a long-lived server
(the messaging gateway, chapter 1.5) where the *same agent object* is reused across many turns,
so per-turn state must be reset carefully. Its turn setup has a comment listing exactly what
must not leak from one message to the next:

```python
# hermes — agent/conversation_loop.py (trimmed)
# Per-turn agent state (the gateway caches agents across turns, so none of this may
# leak into the next message): interim-commentary dedup spans the whole turn but not
# the next; a SessionDB append failure (and its classified cause) halts only this turn; ...
agent._delivered_interim_texts = set()
agent._incremental_persistence_failed = False
agent._last_persistence_error_cause = None
# ...
```

**Lesson:** when an object lives longer than one run, **per-run state is a bug magnet.** Either
reset it explicitly (hermes) or keep it out of long-lived objects entirely (opencode).

---

## Part 2: How is control flow expressed?

A loop with many exit paths (done, retry, compact, truncated, cancelled, error, step limit)
needs a way to say *what happens next*. The three harnesses choose three styles.

### omp: flags and early returns

omp uses a boolean to drive the inner loop, plus `return` for terminal cases:

```ts
// omp — agent-loop.ts (trimmed)
const runnableStop = message.stopReason === "toolUse" || message.stopReason === "stop";
hasMoreToolCalls = runnableStop && toolCalls.length > 0;
// ... many places later may set hasMoreToolCalls = true (truncation recovery,
//     pause_turn continuation, a nudge after a malformed call) or false (terminal tool) ...
```

That's direct and fast. But with many places that can flip `hasMoreToolCalls`, understanding
"why did it continue?" means reading the whole function. It's the style that grows naturally
from the minimal loop, and the one you'll probably start with.

### opencode: tagged outcomes

opencode makes every possible result of a step an explicit, named variant:

```ts
// opencode — packages/core/src/session/runner/step.ts
export type Outcome = Data.TaggedEnum<{
  Completed: { readonly needsContinuation: boolean }
  Retry: {
    readonly error: SessionError.Error
    readonly decision: SessionRunnerRetry.Decision
    readonly freshAssistant?: boolean
  }
  RecoverFull: {}
  Compacted: {}
  OutputLimit: { readonly needsContinuation: boolean }
}>
```

And the loop handles each one with an exhaustive match:

```ts
// opencode — packages/core/src/session/runner/llm.ts (trimmed)
const completed = yield* SessionStep.Outcome.$match(outcome, {
  Completed:   (outcome) => /* … */ outcome.needsContinuation,
  Retry:       (outcome) => /* wait for the backoff, maybe new assistant message */,
  OutputLimit: (outcome) => /* cap at 3 truncations, else inject the continue note */,
  Compacted:   ()        => /* recoverOverflow = false (only compact once), loop again */,
  RecoverFull: ()        => /* recoverContinuation = false, loop again */,
})
if (completed !== undefined) return completed
```

The big benefit: **the compiler checks you handled every case.** Add a new outcome and every
`$match` that doesn't handle it is a type error. The step function decides *what happened*; the
loop decides *what to do about it*. That's the same separation as hermes's error classifier in
chapter 2.3.

Also notice the one-shot flags: after one compaction-due-to-overflow, `recoverOverflow` is set to
`false`, so a second overflow fails instead of compacting forever. That's the "counter, cap,
reset" rule from 2.2, at its simplest (a cap of 1).

### hermes: phases that return verdicts

Hermes breaks each iteration into named **phase functions** and runs them through a helper:

```python
# hermes — agent/conversation_loop.py, _run_conversation_turn (trimmed)
while _prelude_action != "break" and (
    (s.api_call_count < agent.max_iterations and agent.iteration_budget.remaining > 0) or agent._budget_grace_call
):
    if _run_phase(begin_iteration, agent, s).action == "break":
        break
    _run_phase(prepare_iteration, agent, s)
    _run_phase(route_change_offload, agent, s)
    _run_phase(assemble_api_request, agent, s)
    _pg = _run_phase(run_preflight_gate, agent, s)
    if _pg.action == "return":
        return _pg.result
    if _pg.action == "break":
        break
    if _pg.action == "continue":
        continue
    _run_phase(announce_api_call, agent, s)
    # ...
    early_result = _run_api_retry_loop(agent, s)
    # ...
    _v = _run_phase(
        run_tool_round if s.assistant_message.tool_calls else finish_text_response, agent, s
    )
    # ... same return/break/continue handling ...
```

Each phase returns a **verdict** whose `action` tells the loop to `return`, `break`, `continue`,
or carry on. The helper does something unusual: it inspects each phase function's parameter
names and passes in the matching fields from the state object, then copies the verdict's fields
back:

```python
# hermes — agent/conversation_loop.py (trimmed)
def _run_phase(fn, agent, state: _LoopState, **extra):
    """Call phase helper ``fn`` with the loop locals it names, copy its verdict fields back."""
    params = _PHASE_PARAMS.get(fn)
    if params is None:
        params = _PHASE_PARAMS[fn] = tuple(p for p in inspect.signature(fn).parameters if p != "agent")
    verdict = fn(agent, **{n: extra[n] if n in extra else getattr(state, n) for n in params})
    # ... copy verdict fields back onto `state` ...
    return verdict
```

Why? The loop used to be one enormous function with dozens of local variables. Splitting it into
phases while keeping those variables shared is what `_LoopState` plus `_run_phase` achieves. The
loop body now reads like a table of contents: begin, prepare, assemble, preflight, announce, call,
handle tools. Each phase can be read and tested on its own.

### Which style should you use?

| Style | Best when | Watch out for |
|---|---|---|
| Flags + returns (omp) | Starting out; small loops | Hard to see why it continued once it grows |
| Tagged outcomes (opencode) | You want the compiler to check exit paths | Needs a type system that supports it well |
| Phases + verdicts (hermes) | A big loop you need to split up readably | Implicit data flow through a shared state object |

For a first harness: **start with flags, and move to tagged outcomes once you have more than
three or four ways a step can end.** In Python, a small `Enum` or dataclass per outcome with a
`match` statement gets you most of opencode's benefit.

---

## Part 3: How do events reach the UI?

None of the three loops draws anything on screen. All of them **emit** what happened and let
other code render it. That's the decoupling from chapter 2.1. But they emit differently.

- **omp**: an in-process `EventStream`. The loop pushes typed events (`turn_start`,
  `message_start`, `message_end`, `tool_execution_start`, `tool_execution_update`,
  `tool_execution_end`, `turn_end`, `agent_end`, …). Subscribers (the TUI, RPC mode, the session
  writer) consume them. Tools can stream partial progress through the
  `tool_execution_update` event, which is how a long `bash` shows live output.
- **opencode**: a **bus** of durable session events (`bus.publish(SessionEvent.Step.Ended, …)`).
  Because the server and UI are separate processes, events travel over the HTTP API to whichever
  clients are connected (TUI, desktop, SDK). Events are both the UI feed *and* the database
  record.
- **hermes**: callbacks (a `stream_callback` for text deltas, status printers like
  `_vprint`) and, in gateway mode, messages sent to the chat platform.

The trend is clear: **the bigger and more multi-frontend the harness, the more its events look
like a public protocol.** If you plan to ever have more than one UI, design your loop's events
like an API from day one.

---

## Part 4: Talking to a running agent

You've used this in Claude Code: while the agent works, you type "actually, use pnpm, not npm",
and it picks that up. How do harnesses deliver a message **into a run that's already going**?

The core difficulty is the **pairing rule** (chapter 1.3). If the model has just made tool calls,
the next message *must* contain their results. You can't slip a user message in between. So new
input can only be delivered at **safe boundaries**.

### omp: three kinds of queued input

omp distinguishes several kinds of input that can arrive during a run:

- **Steering**: "change what you're doing", delivered at the next turn boundary (after the
  current tool batch finishes).
- **Follow-up**: "do this after you're done", delivered only when the agent would otherwise
  stop (that's what the outer loop is for, chapter 2.1).
- **Asides**: non-interrupting notices (for example, "a background job you started has
  finished"). Mid-work they're folded into the next turn alongside any steering; at a stop
  boundary they're batched together with queued follow-ups.

When steering arrives while tools are running, omp has to decide what to do with those tools.
The executor's comments lay out the policy:

```ts
// omp — agent-loop.ts, executeToolCalls (comments, trimmed)
// Cooperative channel: aborted when queued steering (or an interrupting
// peer IRC) is detected mid-batch. Tools receive it via tool context
// (`ctx.steeringSignal`) and MAY react — e.g. an auto-backgroundable bash
// backgrounds itself so the message injects promptly — but it never kills
// anything; ignoring it is always safe.

// Interruptible tools (pure waits: wait, vibe) observe steering +
// external + IRC aborts. Every other tool sees ONLY the external signal:
// neither queued steering nor a peer IRC ever hard-kills a partially
// side-effecting foreground tool (e.g. `bash`) — those get the cooperative
// `steeringSignal` above, and the message injects at the next boundary.
```

So steering:

1. **Hard-aborts pure waits** (nothing is lost by cutting a wait short).
2. **Politely signals** everything else. A long-running `bash` can choose to move itself to the
   background so the agent can respond to you right away.
3. **Never kills** a side-effecting tool. The message waits for the batch boundary.

omp even has **live steering**: with some providers, a steering message can be accepted *during*
the model's response, and the loop tracks which steering messages actually reached the model
(`liveAccepted`) and which didn't (`liveDeferred`), so none are lost or duplicated.

### opencode: a durable inbox

In opencode, a user prompt doesn't go straight into the conversation. It goes into a durable
**inbox** first:

> `Session.prompt(...)` publishes `session.inbox.enqueued`, whose projection inserts one durable
> `session_inbox` row, before scheduling advisory `SessionExecution.wake(sessionID)`.
> *(from opencode's contributor guide)*

The runner then pulls from the inbox at boundaries, and *how far* it reaches depends on where it
is:

```ts
// opencode — packages/core/src/session/runner/index.ts
/**
 * How far a boundary reaches into the inbox. A step boundary mid-turn takes steers only. Entry and
 * idle boundaries also take a queued control at the queue head, and a queued prompt there unless
 * the drain only settles steered intent. A continued turn never takes queued prompts.
 */
export const reach = (at: Position, entering: boolean, promotable: Promotable): Reach => {
  if (at._tag === "Continue") return entering ? "control" : "steer"
  return promotable === "steer" ? "control" : "input"
}
```

In plain terms:

- **Mid-run (between steps):** only *steering* messages are delivered.
- **At the start or when going idle:** control operations and the next queued prompt can be
  delivered too.

And per the guide, "Prompts steer by default": a message typed while the agent works is treated
as steering unless marked otherwise. Because the inbox is durable, a message typed just before a
crash isn't lost. It's in the database, waiting.

### hermes: `/steer` after the tool batch

Hermes has an explicit `/steer` command. The text is held in a pending slot and delivered at the
end of the current tool batch, as a new user message right after the tool results:

```python
# hermes — agent/agent_runtime_helpers.py (trimmed)
def apply_pending_steer_to_tool_results(agent, messages: list, num_tool_msgs: int) -> None:
    """Persist any pending /steer text as a standalone user message.

    Called at the end of a tool-call batch, before the next API call.

    The steer is emitted as a NEW ``role:"user"`` message appended after the
    last tool result (marker text included), so:

    - the model still sees the self-describing out-of-band marker [...];
    - message-role alternation stays legal — ``assistant(tool_calls) → tool →
      user`` is the documented "user jumped in mid-run" pattern [...];
    - the appended dict carries no ``_DB_PERSISTED_MARKER`` yet, so the next
      ``_flush_messages_to_session_db`` writes it to the session store — the
      steer text finally becomes part of the durable transcript instead of
      being smeared onto an already-persisted tool row that append-only
      persistence never rewrites (replayed histories then diverge from the
      live request bytes and break the provider prompt cache).
    """
    # ...
    if target is None:
        # No tool result in this batch (e.g. all skipped by interrupt);
        # requeue so the fallback path delivers it as a normal next-turn
        # user message (which persists like any other user turn).
        _requeue_pending_steer(agent, steer_text)
        return
    messages.append(steer_user_row(steer_text))
```

This docstring records a real design evolution, and it's worth understanding:

- **Earlier**, the steer text was appended *into* the last tool result's content (the same trick
  you saw for the time-budget notice in 2.2).
- **The problem:** hermes's session store is **append-only**, and that tool row had already been
  saved. So the live request said "tool result + steer text", while the saved history said
  "tool result" alone. When the session was later reloaded, the history no longer matched what
  had actually been sent. That broke the **prompt cache** (the prefix changed) and the record of
  what really happened.
- **The fix:** emit the steer as its own new `user` message after the tool results. That's a
  legal sequence in the OpenAI-style format hermes uses (`assistant(tool_calls) → tool → user`),
  it's persisted normally, and history matches reality.

Also note the fallback: if there's no tool result to follow (e.g. everything was skipped), the
steer is **requeued** rather than dropped. Losing what the user typed is one of the worst bugs a
harness can have. All three designs go out of their way to prevent it.

### The common principles

1. **Deliver only at safe boundaries**, never between a tool call and its result.
2. **Don't kill side-effecting work** to deliver a message faster. Signal it cooperatively.
3. **Never lose user input.** Queue it, requeue it, or persist it first.
4. **The saved history must match what was sent.** Otherwise caching and replay break.

---

## Part 5: What to borrow for your own harness

Here's a practical synthesis: a recommended design for a first serious harness, taking the best
idea from each where it's cheap.

| Decision | Recommendation | Borrowed from |
|---|---|---|
| Loop structure | One `while` over steps; a step = one model call + its tool batch | all three |
| Continue? | "Are there tool calls in the content?", not the stop reason alone | all three (omp documents why) |
| Step results | A small enum of outcomes, handled with `match` | opencode |
| Persistence | Append every message to a JSONL or SQLite log **as it happens** | hermes / opencode |
| UI | Loop emits typed events; UI subscribes | omp |
| Tool scheduling | Conservative planner: allowlisted readers in parallel, everything else sequential | hermes |
| Pairing | One function guarantees every call gets a result, on every exit path | all three |
| Mid-run input | A queue drained at step boundaries; requeue on failure | all three |
| Limits | Step cap with a final summary call; doom-loop detection on (tool, args, result) | opencode / hermes |
| Retries | Classify errors → strategy; backoff + jitter + cap; visible retry events | hermes / opencode |

You don't need event sourcing, speculative execution, live steering, or 60 providers for a
first version. You *do* need the pairing invariant, the event seam, persistence as you go, and
graceful limits from the very beginning, because they're painful to retrofit.

---

## Key takeaways

1. **Where state lives** is the deepest design choice. **omp**: in memory, persisted by
   subscribers (library-friendly). **opencode**: database-first, event-sourced, reloaded every
   step (crash-proof, multi-client). **hermes**: in memory, flushed as it goes, in a long-lived
   agent (per-turn state must be reset carefully).
2. **Control flow**: flags + returns (simple, grows messy), tagged outcomes (compiler-checked),
   or phases + verdicts (readable decomposition of a big loop).
3. **The loop emits events; it never renders.** Multi-frontend harnesses treat those events as a
   protocol.
4. **Mid-run user input** is delivered only at safe boundaries, never kills side-effecting work,
   is never lost, and must be persisted exactly as sent.
5. For your first harness: **steps + outcomes + events + persist-as-you-go + pairing invariant +
   graceful limits.** Add the sophistication later.

---

## Check your understanding

1. opencode reloads context from the database before every step. Name one benefit and one cost.
2. What advantage does opencode's `Outcome` tagged enum give over omp's `hasMoreToolCalls` flag
   when someone adds a new way for a step to end?
3. Why can't a harness deliver a user's steering message immediately after the model emits tool
   calls, before the results?
4. Hermes changed `/steer` from "append to the last tool result" to "a new user message after the
   tool results". What went wrong with the old approach?

<details>
<summary>Answers</summary>

1. Benefit: crash recovery and multi-client consistency, since nothing important lives only in
   memory. Cost: a database round-trip per step and more complex code (all in-flight state must
   be expressible as durable events).
2. Exhaustiveness checking: every `$match` that doesn't handle the new outcome becomes a compile
   error, so no exit path can be silently forgotten.
3. The pairing rule: the message after an assistant message with tool calls must contain all
   their results. Inserting a user message between them makes the transcript invalid.
4. The tool row was already persisted in an append-only store, so the saved history (without the
   steer) diverged from what was actually sent (with the steer). Replays broke the prompt cache
   and misrepresented what the model saw.

</details>

---

## Module 2 complete

You now understand the heart of every harness: how the loop is built, when it stops, how it
survives failure, how it runs tools in parallel safely, and how three production harnesses make
different trade-offs.

> **Try it (optional):** Open a Claude Code session on a small task, then afterwards look at the
> session transcript (Claude Code stores sessions as JSONL files under `~/.claude/projects/`).
> Label each model call as a step, mark where tool batches ran, and find any point where your
> own mid-run message was delivered. Which boundary was it delivered at?

**Next:** Module 3 — Tools: giving the model hands *(coming next)*.
