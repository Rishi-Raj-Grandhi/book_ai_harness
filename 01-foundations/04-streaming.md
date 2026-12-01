# 1.4 — Streaming

> **Module 1 · Foundations: what the model actually sees**
> Reading time: ~25 minutes
> You'll learn: why every harness streams, what Server-Sent Events look like on the wire,
> the exact event sequence for text and tool calls, the "partial JSON" problem, how
> harnesses define their own stream events, and what to do when a stream dies halfway.

---

## Why stream at all?

In the previous chapters, a request went out and a complete response came back. That's
**non-streaming** mode. It works, but for an agent it has serious problems:

1. **Perceived latency.** A long answer might take 30 seconds to generate. With no output
   until the end, the user stares at a spinner and wonders if it's broken.
2. **No early cancellation.** If the model is heading the wrong way, the user can't see that
   until it's done, after you've already paid for every token.
3. **Tool previews.** When the model is writing a 300-line file via a `write_file` call, the
   UI can show the code appearing live, but only if the arguments stream in.
4. **Earlier tool execution.** If a response contains three tool calls, the harness can start
   running the first one *while the model is still writing the second.* (opencode does this,
   as you'll see below.)
5. **Long-request reliability.** A long silent HTTP request is more likely to be killed by
   proxies and timeouts than one that's continuously sending data.

So in practice, **every interactive harness streams**. Non-streaming calls survive only for
small background jobs (generating a session title, a one-shot classification).

---

## Part 1: Server-Sent Events (SSE)

Most providers stream using **Server-Sent Events**, a simple, old web standard. The HTTP
response stays open, and the server writes a series of text events, each terminated by a
blank line:

```
event: <event-type>
data: <JSON payload>

event: <event-type>
data: <JSON payload>

```

That's the entire format. The client reads the response body line by line, collects `event:`
and `data:` lines, and on each blank line it has one complete event to process.

You enable it with `"stream": true` in the request. The response comes back with content type
`text/event-stream`.

---

## Part 2: The Anthropic event sequence

### A text-only response

Ask "Say hi in three words" with streaming on, and the raw bytes look like this (IDs and
usage shortened):

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_01...","role":"assistant","content":[],"stop_reason":null,"usage":{"input_tokens":12,"output_tokens":1}}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Hello"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":" there,"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":" friend!"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":6}}

event: message_stop
data: {"type":"message_stop"}
```

The structure is **nested**: one message contains content blocks, and each block receives
deltas.

```
message_start
│
├── content_block_start (index 0, type text)
│     content_block_delta  "Hello"
│     content_block_delta  " there,"
│     content_block_delta  " friend!"
│   content_block_stop (index 0)
│
message_delta   (stop_reason, final usage)
message_stop
```

| Event | Meaning |
|---|---|
| `message_start` | A new assistant message begins. Initial usage (input tokens) is known here. |
| `content_block_start` | A new block at position `index` begins, of a given type. |
| `content_block_delta` | A piece of the block at `index`. |
| `content_block_stop` | The block at `index` is complete. |
| `message_delta` | Message-level updates: **the stop reason** and final output usage. |
| `message_stop` | The stream is finished. |
| `ping` | Keep-alive. Ignore it. |
| `error` | Something went wrong mid-stream (e.g. overloaded). |

Two things beginners miss:

- **The stop reason arrives near the very end**, in `message_delta`. You don't know whether
  the model wants a tool run until the stream is nearly over.
- **Blocks are identified by `index`**, not by arrival order of events. Your accumulator keeps
  a map from index to block.

### A tool call

Now ask something that triggers `read_file`. The tool block streams its **arguments as raw
JSON text, in fragments**:

```
event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"toolu_01T1x...","name":"read_file","input":{}}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"{\"pa"}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"th\": \"src/ma"}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"in.py\"}"}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"tool_use"},"usage":{"output_tokens":41}}
```

The `name` and `id` arrive up front in `content_block_start`. The arguments arrive as string
fragments: `{"pa` + `th": "src/ma` + `in.py"}`. Only when you concatenate them all do you get
valid JSON: `{"path": "src/main.py"}`.

---

## Part 3: The partial JSON problem

`{"pa` is not valid JSON. Neither is `{"path": "src/ma`. So you have a choice:

1. **Wait** until `content_block_stop`, then `JSON.parse` the full string. Simple and correct.
   This is what you use to *execute* the tool.
2. **Parse partially** as you go, for live UI previews (show the file path, or code being
   written, as it streams).

Option 2 requires a **partial JSON parser**: one that takes `{"path": "src/ma` and returns
its best guess so far, `{ path: "src/ma" }`, by closing unterminated strings and objects.

Here's how omp handles `input_json_delta`, from its Anthropic provider (trimmed):

```ts
// omp — packages/ai/src/providers/anthropic.ts (trimmed)
} else if (delta.type === "input_json_delta") {
	if (block?.type !== "toolCall") {
		reportAnthropicEnvelopeAnomaly(`received input_json_delta for ${open.kind} block`);
		continue;
	}
	block[kStreamingPartialJson] += delta.partial_json;
	const throttled = parseStreamingJsonThrottled(
		block[kStreamingPartialJson],
		block[kStreamingLastParseLen] ?? 0,
	);
	if (throttled) {
		block.arguments = throttled.value;
		block[kStreamingLastParseLen] = throttled.parsedLen;
	}
	pushToolCallEvent({
		type: "toolcall_delta",
		contentIndex,
		delta: delta.partial_json,
		partial: output,
	});
}
```

Step by step:

1. **Sanity check.** A JSON delta should only arrive for a tool-call block. If it doesn't,
   log an anomaly and skip. Providers and proxies do send malformed streams, so don't crash.
2. **Accumulate** the raw fragment onto a hidden buffer (`kStreamingPartialJson` is a
   JavaScript `Symbol` key, a way to attach private data to an object without it showing up
   in normal serialization).
3. **Parse partially, but throttled.** Re-parsing the whole growing string on every tiny
   fragment would be wasteful (for a 50KB file write, that's thousands of re-parses). So
   `parseStreamingJsonThrottled` only re-parses when enough new text has arrived since the
   last parse (`kStreamingLastParseLen`).
4. **Emit a normalized event** (`toolcall_delta`) for the rest of the harness: the UI,
   loggers, and so on.

omp's contributor guide even warns about a subtle consequence of the throttling:

> Parsed args lag until a JSON object closes, which makes inline env assignments appear only
> at the end.

In other words, the parsed preview is always a bit behind the raw text. For the bash tool's
live preview, omp shows the raw partial JSON instead of the parsed args so the user sees the
command as it's typed. Streaming UIs are full of details like this.

### The OpenAI version: assembling by index

In OpenAI's Chat Completions streaming, tool calls arrive inside `choices[0].delta.tool_calls`
as a list of fragments, each tagged with an `index` saying which call it belongs to. The first
fragment for a call carries its `id` and `function.name`; later ones carry pieces of
`function.arguments`:

```
data: {"choices":[{"delta":{"tool_calls":[{"index":0,"id":"call_abc","type":"function","function":{"name":"read_file","arguments":""}}]}}]}
data: {"choices":[{"delta":{"tool_calls":[{"index":0,"function":{"arguments":"{\"path\":"}}]}}]}
data: {"choices":[{"delta":{"tool_calls":[{"index":0,"function":{"arguments":" \"main.py\"}"}}]}}]}
data: {"choices":[{"delta":{},"finish_reason":"tool_calls"}]}
data: [DONE]
```

(No `event:` lines here. OpenAI uses only `data:` lines, and ends with a literal `[DONE]`.)

Hermes, which speaks this format natively, feeds each fragment into an accumulator:

```python
# hermes — agent/chat_completion_helpers.py (trimmed)
delta_tool_calls = getattr(delta, "tool_calls", None)
if delta_tool_calls:
    _flush_pending_stream_text()
    for tc_delta in delta_tool_calls:
        name = tool_calls.feed(tc_delta)
        if name is not None:
            self._emit_tool_started(name)
            # Lets the stub-builder warn if streaming dies before the args
            # complete instead of silently discarding the action.
            self.result["partial_tool_names"].append(name)
# ... after the stream ends:
tool_calls.materialize()
```

`feed` appends each fragment to the right call by index, and returns the name the first time a
call appears so the UI can say "running read_file…". `materialize` turns the accumulated
strings into final tool calls once the stream ends. Notice the comment about
`partial_tool_names`: hermes remembers which tools *started* streaming, so if the connection
dies before their arguments complete, it can warn the user instead of silently dropping the
action.

### Writing your own accumulator

Here's a minimal Anthropic stream accumulator in Python. This is our own teaching code, not
from any of the repos, but it's structurally what they all do:

```python
import json

def accumulate(events):
    """Turn a sequence of Anthropic stream events into a final message."""
    blocks = {}          # index -> block dict
    raw_json = {}        # index -> accumulated partial_json string
    stop_reason = None

    for ev in events:
        t = ev["type"]
        if t == "content_block_start":
            blocks[ev["index"]] = dict(ev["content_block"])
            if blocks[ev["index"]]["type"] == "tool_use":
                raw_json[ev["index"]] = ""
        elif t == "content_block_delta":
            i, d = ev["index"], ev["delta"]
            if d["type"] == "text_delta":
                blocks[i]["text"] += d["text"]
                print(d["text"], end="", flush=True)      # live output
            elif d["type"] == "input_json_delta":
                raw_json[i] += d["partial_json"]
        elif t == "content_block_stop":
            i = ev["index"]
            if blocks[i]["type"] == "tool_use":
                text = raw_json[i] or "{}"
                blocks[i]["input"] = json.loads(text)     # only parse when complete
        elif t == "message_delta":
            stop_reason = ev["delta"].get("stop_reason") or stop_reason

    content = [blocks[i] for i in sorted(blocks)]
    return {"role": "assistant", "content": content, "stop_reason": stop_reason}
```

Real SDKs ship a helper that does this for you (e.g. the Anthropic SDKs' stream helpers that
give you a final message at the end). But knowing what's inside matters when things break.

---

## Part 4: Harnesses define their own stream events

Just as harnesses normalize messages and stop reasons, they normalize **stream events**. The
rest of the harness (UI, logging, the agent loop) consumes one internal event type, no matter
which provider produced it. Here is omp's, verbatim:

```ts
// omp — packages/ai/src/types.ts
export type AssistantMessageEvent =
	| { type: "start"; contentIndex?: undefined; partial: AssistantMessage }
	| { type: "text_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "text_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "text_end"; contentIndex: number; content: string; partial: AssistantMessage }
	| { type: "thinking_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "thinking_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "thinking_end"; contentIndex: number; content: string; partial: AssistantMessage }
	| { type: "image_end"; contentIndex: number; content: ImageContent; partial: AssistantMessage }
	| { type: "toolcall_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "toolcall_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "toolcall_end"; contentIndex: number; toolCall: ToolCall; partial: AssistantMessage }
	| {
			type: "done";
			contentIndex?: undefined;
			reason: Extract<StopReason, "stop" | "length" | "toolUse">;
			message: AssistantMessage;
	  }
	| {
			type: "error";
			contentIndex?: undefined;
			reason: Extract<StopReason, "aborted" | "error">;
			error: AssistantMessage;
	  };
```

This is a **discriminated union**: a TypeScript pattern where each variant has a `type` field,
and checking `type` tells the compiler which other fields exist. Some design choices worth
noticing:

- **Start / delta / end per block kind** (text, thinking, toolcall). It mirrors Anthropic's
  nesting but is provider-neutral.
- **Every event carries `partial`**: the whole message assembled *so far*. A UI component
  doesn't need its own accumulator. It can just render `partial`. This is a convenience
  trade-off: more memory churn, much simpler consumers.
- **`toolcall_end` carries the final parsed `toolCall`.** Consumers get guaranteed-complete
  arguments at that moment.
- **Two terminal events**: `done` (with the normal reasons `stop`/`length`/`toolUse`) and
  `error` (with `aborted`/`error`). The type system enforces that a `done` event can never
  have reason `"aborted"`. That makes a whole class of bugs impossible to write.

If you build your own harness, defining this event type early is one of the best decisions
you can make. It's the seam between "talking to providers" and "everything else".

---

## Part 5: Acting on the stream (starting tools early)

Since tool calls finish one at a time inside the stream, a harness *could* start running a
tool as soon as its block completes, rather than waiting for the whole message. opencode does
exactly this. Its step function consumes the provider stream and forks a tool execution the
moment a tool-call event appears:

```ts
// opencode — packages/core/src/session/runner/step.ts (trimmed)
const providerStream = llm.stream(input.prepared.request, input.prepared.options).pipe(
  Stream.runForEach((event) =>
    Effect.gen(function* () {
      yield* publisher.publish(event)
      if (event.type !== "tool-call" || event.providerExecuted) return
      const cancel = makeCancel()
      toolRuns.push({
        call: event,
        cancel,
        fiber: yield* /* run executeTool(event, cancel), then truncate output, then publish result */
          .pipe(Effect.forkScoped),
      })
    }),
  ),
)
```

Read `forkScoped` as "start this in the background, tied to the lifetime of this step". A
**fiber** in Effect is like a lightweight thread or a promise you can cancel. So:

1. Every stream event is published (to the UI, the database, and so on).
2. If the event is a completed tool call (and not one the provider ran itself,
   `providerExecuted`, which happens with server-side tools like web search), start running
   it **immediately in the background**.
3. After the stream ends, the step waits for all those background tool runs to finish.

If the model writes three slow tool calls, the first one is already running while the model
types the third. omp has a related, more elaborate mechanism it calls "speculative execution",
which you'll meet in chapter 2.4. The trade-off: you're acting on a response whose final stop
reason you don't know yet. If the stream later fails or turns out truncated, you may have run
a tool for a turn that gets discarded. That's acceptable for safe tools and needs care for
side-effecting ones.

---

## Part 6: When a stream dies halfway

Non-streaming requests either succeed or fail. Streams can do something nastier: **fail after
partially succeeding.** The model has written two paragraphs and half a tool call, and then
the connection drops.

Now what? You've already shown text to the user. You can't silently retry, because the new
response will be *different* (models aren't deterministic) and the user would see the answer
change, or text duplicated.

opencode's rule is visible right in its retry decision:

```ts
// opencode — packages/core/src/session/runner/step.ts (trimmed)
if (llmError && retry?.retry && !recorded.outputStarted) {
  // Retry state projects onto the existing assistant, even before it has produced output.
  yield* publisher.startAssistant()
  return Outcome.Retry({ error: llmError, decision: retry })
}
if (llmError) yield* publisher.failAssistant(llmError)
// ...
if (llmError && retry?.retry && tools.declines.length === 0 && !tools.interrupted)
  return Outcome.Retry({ error: llmError, decision: retry, freshAssistant: true })
```

Two separate retry paths:

- **Nothing was output yet** (`!recorded.outputStarted`): retry transparently, reusing the
  same assistant message. The user never saw anything.
- **Output had started:** first mark the partial assistant message as failed (it stays in
  history as a record of what happened), then retry with a **fresh** assistant message
  (`freshAssistant: true`). The user sees "this attempt failed" followed by a new attempt.
  That's honest and avoids silently rewriting what they already read.

And truncated tool arguments are refused, not "repaired". Hermes checks whether broken JSON
arguments look cut off and refuses to execute them:

```python
# hermes — agent/turn_tool_validation.py (trimmed)
# Routers may rewrite finish_reason "length" → "tool_calls", hiding
# truncation; args not ending in } or ] (stripped) were cut off
# mid-stream.
_truncated = any(
    not (tc.function.arguments or "").rstrip().endswith(("}", "]"))
    for tc in tool_calls if tc.function.name in invalid_names
)
if _truncated:
    agent._vprint(
        f"{agent.log_prefix}⚠️  Truncated tool call arguments detected "
        f"(finish_reason={finish_reason!r}) — refusing to execute.",
        force=True, diagnostic=True,
    )
```

Look at the comment: *"Routers may rewrite finish_reason 'length' → 'tool_calls', hiding
truncation."* Some intermediary services lie about the stop reason, so hermes doesn't trust
it alone. It checks the actual data. **Trust the bytes, not the label.**

---

## Key takeaways

1. **Stream everything interactive.** It gives live output, early cancellation, tool previews,
   earlier tool execution, and fewer timeout deaths.
2. **SSE** is just `event:`/`data:` lines separated by blank lines over a long-lived HTTP
   response.
3. Anthropic's stream is **nested**: message → blocks (by `index`) → deltas. **The stop reason
   comes at the end** in `message_delta`.
4. Tool arguments stream as **partial JSON fragments**. Parse fully only at block end for
   execution. Use a (throttled) partial parser only for previews.
5. Define an **internal stream event type** (like omp's `AssistantMessageEvent`). It's the
   seam between providers and everything else.
6. Harnesses can **start tools as soon as each call completes** (opencode), with the trade-off
   of acting before the final stop reason is known.
7. A stream that **fails after output started** can't be silently retried. Mark the partial
   attempt and retry fresh. **Never execute truncated tool arguments.**

---

## Check your understanding

1. At which event do you first know the model wants to call a tool? At which event do you
   know its full arguments? At which event do you know the stop reason?
2. Why does omp throttle partial JSON parsing instead of re-parsing on every delta?
3. A stream fails after the model has printed two sentences. Why is "just retry the request"
   a bad user experience, and what does opencode do instead?
4. Why does hermes check whether arguments end in `}` or `]` instead of trusting
   `finish_reason`?

<details>
<summary>Answers</summary>

1. You know a tool call is *starting* at `content_block_start` (type `tool_use`, with name and
   id). You know its full arguments at that block's `content_block_stop`. The stop reason
   arrives in `message_delta` near the end.
2. Re-parsing the entire growing string on every tiny fragment is wasted work that grows with
   the argument size (a large file write would be re-parsed thousands of times). Throttling
   bounds the cost; the preview just lags slightly.
3. The retry produces a *different* response, so the text the user already read would change
   or duplicate. opencode marks the partial attempt as failed (keeping it visible) and retries
   with a fresh assistant message.
4. Because intermediaries (routers/proxies) sometimes rewrite `length` to `tool_calls`, hiding
   truncation. Checking the actual argument bytes catches it anyway.

</details>

---

**Next:** [1.5 — Anatomy of a harness](./05-anatomy-of-a-harness.md). We zoom out and map
every part of a harness onto omp, opencode, and hermes.
