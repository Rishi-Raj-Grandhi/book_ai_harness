# 1.2 — The Messages API

> **Module 1 · Foundations: what the model actually sees**
> Reading time: ~25 minutes
> You'll learn: the exact shape of a request and a response, what roles and content blocks
> are, what stop reasons mean, how usage is reported, and why every harness translates
> provider formats into its own internal types.

---

## The one HTTP call underneath everything

Every agent harness, however large, eventually boils down to one kind of operation: an HTTP
`POST` to a model provider with a JSON body, which returns JSON. omp has around 4,000 lines
of code in its agent loop, but each turn still does exactly that.

In this chapter we'll use **Anthropic's Messages API** as the main example, because it's
clean and its concepts map directly onto what harnesses do. We'll then compare it with the
**OpenAI Chat Completions** format, because many harnesses (hermes in particular) speak that
dialect too, and seeing both explains why harnesses build translation layers.

---

## Part 1: The request

Here's a complete, minimal request. Every field is labeled below.

```http
POST https://api.anthropic.com/v1/messages
x-api-key: $ANTHROPIC_API_KEY
anthropic-version: 2023-06-01
content-type: application/json
```

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 1024,
  "system": "You are a concise coding assistant. The user is on Windows.",
  "messages": [
    { "role": "user", "content": "What does `git stash` do? One sentence." }
  ]
}
```

| Field | Meaning |
|---|---|
| `model` | Which model to run. Different models have different context windows, prices, and capabilities. |
| `max_tokens` | Hard cap on **output** tokens for this response. If the model hits it, it stops mid-thought. |
| `system` | The **system prompt**: instructions that frame the whole conversation. Not part of `messages`. |
| `messages` | The conversation so far, oldest first. Each has a `role` and `content`. |

Optional fields you'll meet constantly in harness code:

| Field | Meaning |
|---|---|
| `tools` | Definitions of tools the model may call (chapter 1.3). |
| `tool_choice` | Whether the model *may*, *must*, or *must not* call tools. |
| `stream` | `true` to receive the response incrementally (chapter 1.4). |
| `temperature` | How random the sampling is. Agents usually leave this at the default. |
| `stop_sequences` | Strings that, if generated, end the response early. |
| `thinking` | Enables extended reasoning ("thinking") before the visible answer, with a token budget. |

### Roles

There are only two roles in `messages`:

- **`user`**: input *to* the model. That includes what the human typed, and also (perhaps
  surprisingly) **tool results**. From the model's point of view, a tool result is
  information coming from "the outside world", so it's sent in a `user` message.
- **`assistant`**: what the model previously generated. The harness sends the model's own
  past outputs back so it can see what it already said and did.

There's an **alternation rule**: messages generally alternate `user` → `assistant` → `user` →
… . Consecutive same-role messages are either merged by the provider or rejected, depending on
the provider. Some strict providers reject them outright. Hermes's error classifier even has a
category for this:

```python
# hermes — agent/error_classifier.py (one line from the FailoverReason enum)
role_alternation = "role_alternation"  # Strict chat template rejected adjacent same-role messages — merge them for this destination and retry
```

That one line tells you something about production life: different providers enforce the
rules differently, and the harness has to repair the transcript to suit whichever one it's
talking to.

### Content: strings vs content blocks

In the request above, `content` was a plain string. That's shorthand. The full form is an
**array of content blocks**, and harnesses always use the full form:

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "Why is this test failing?" },
    { "type": "image", "source": { "type": "base64", "media_type": "image/png", "data": "iVBORw0..." } }
  ]
}
```

The block types you need to know:

| Block type | Appears in | Purpose |
|---|---|---|
| `text` | user, assistant | Plain text |
| `image` | user | A screenshot, diagram, etc. |
| `tool_use` | assistant | The model asking the harness to run a tool (chapter 1.3) |
| `tool_result` | user | The harness reporting what the tool returned (chapter 1.3) |
| `thinking` | assistant | The model's reasoning, if extended thinking is enabled |

A single assistant message can contain several blocks. For example: some thinking, then a
sentence of text, then two tool calls. **That's normal and your harness must handle it.**

### Where the system prompt lives

In Anthropic's API, `system` is a top-level field, separate from `messages`. In OpenAI's Chat
Completions, it's the first message with `role: "system"`. It's the same concept placed in a
different spot. This is the first of many small format differences that harnesses smooth over.

---

## Part 2: The response

Here's the response to our request:

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-sonnet-5-5",
  "content": [
    {
      "type": "text",
      "text": "`git stash` temporarily shelves your uncommitted changes so you get a clean working tree, and lets you reapply them later with `git stash pop`."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 31,
    "output_tokens": 38,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0
  }
}
```

| Field | Meaning |
|---|---|
| `id` | Unique ID for this response. Useful in logs and bug reports. |
| `role` | Always `assistant`. |
| `content` | Array of content blocks: what the model generated. |
| `stop_reason` | **Why** the model stopped. This is the most important field for a harness. |
| `usage` | Exact token accounting for this request. |

To continue the conversation, the harness appends this message *as-is* to its transcript
(role `assistant`, same `content` array), adds the next user message, and sends the whole
thing again (remember: stateless).

### Stop reasons: the harness's steering wheel

The agent loop (Module 2) is essentially one big `switch` on `stop_reason`. The common
values:

| `stop_reason` | What happened | What the harness typically does |
|---|---|---|
| `end_turn` | The model finished what it wanted to say. | Show the answer; wait for the user. |
| `tool_use` | The model wants one or more tools run. | Run them, send results, call again. |
| `max_tokens` | Output hit the `max_tokens` cap. | The answer is **truncated**. Continue, or handle as an error. |
| `stop_sequence` | A configured stop string was generated. | Treat like `end_turn`, usually. |
| `pause_turn` | The provider paused a long-running turn. | Send the message back so the model can continue. |
| `refusal` | The model declined for safety reasons. | Surface it; don't retry the same input. |

`max_tokens` deserves special attention for agents. If the model was in the middle of writing
a tool call when it got cut off, the tool call's arguments are **incomplete JSON**. Running a
half-written `edit` or `bash` command would be dangerous. Production harnesses explicitly
refuse to run tool calls from a truncated response. Here's the comment from omp's loop:

```ts
// omp — packages/agent/src/agent-loop.ts (comment, trimmed)
// `length` (max_tokens) is the one reason we must NOT run: the
// trailing tool_use may be truncated with incomplete arguments — those calls
// are abandoned below.
```

(omp calls this stop reason `length`, not `max_tokens`. We'll see why in Part 4.)

### Usage: where the money goes

The `usage` block is exact accounting from the provider:

- `input_tokens`: tokens read **at full price** (the part not served from cache).
- `output_tokens`: tokens generated. Output is typically several times more expensive per
  token than input.
- `cache_creation_input_tokens`: tokens written into the prompt cache on this request.
- `cache_read_input_tokens`: tokens served from cache, at a large discount.

A healthy long-running agent session shows **most** input tokens in `cache_read_input_tokens`.
If you see big `input_tokens` on every step, something is changing the prompt prefix and
breaking the cache. That's a real, common, expensive bug.

Harnesses record usage on every step. opencode, for example, attaches it to its tracing
spans right after each model call:

```ts
// opencode — packages/core/src/session/runner/step.ts (trimmed)
const tokens = recorded.finish?.usage
yield* Effect.annotateCurrentSpan({
  ...(tokens?.inputTokens === undefined ? {} : { "gen_ai.usage.input_tokens": tokens.inputTokens }),
  ...(tokens?.outputTokens === undefined ? {} : { "gen_ai.usage.output_tokens": tokens.outputTokens }),
  ...(tokens?.cacheReadInputTokens === undefined
    ? {}
    : { "gen_ai.usage.cache_read.input_tokens": tokens.cacheReadInputTokens }),
  // ...
})
```

Those `gen_ai.*` names come from **OpenTelemetry's GenAI semantic conventions**, a
cross-industry standard for naming LLM metrics. Using the standard names means any
observability tool can understand the data.

---

## Part 3: Doing it in code

You rarely write the raw HTTP yourself. Providers ship SDKs. Here's the same request in
Python with the official `anthropic` package:

```python
import anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from the environment

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    system="You are a concise coding assistant. The user is on Windows.",
    messages=[
        {"role": "user", "content": "What does `git stash` do? One sentence."},
    ],
)

print(response.stop_reason)           # "end_turn"
for block in response.content:
    if block.type == "text":
        print(block.text)
print(response.usage.input_tokens, response.usage.output_tokens)
```

And a two-turn conversation, showing how the harness carries history:

```python
history = [{"role": "user", "content": "Name a Python web framework."}]

r1 = client.messages.create(model="claude-sonnet-5-5", max_tokens=200, messages=history)
history.append({"role": "assistant", "content": r1.content})   # append the model's reply verbatim

history.append({"role": "user", "content": "What's its main competitor?"})
r2 = client.messages.create(model="claude-sonnet-5-5", max_tokens=200, messages=history)
# r2 can answer "its" correctly only because r1's answer was re-sent in `history`.
```

That `history` list is, in miniature, the "session" of every harness you'll study.

---

## Part 4: Different providers, different shapes

Now the same conversation in **OpenAI Chat Completions** format, which is also used by many
OpenAI-compatible providers (local models, aggregators like OpenRouter, and others):

```json
{
  "model": "some-model",
  "max_tokens": 1024,
  "messages": [
    { "role": "system", "content": "You are a concise coding assistant." },
    { "role": "user", "content": "What does `git stash` do? One sentence." }
  ]
}
```

Response (trimmed):

```json
{
  "choices": [
    {
      "message": { "role": "assistant", "content": "`git stash` temporarily shelves..." },
      "finish_reason": "stop"
    }
  ],
  "usage": { "prompt_tokens": 31, "completion_tokens": 38 }
}
```

Same ideas, different names:

| Concept | Anthropic Messages | OpenAI Chat Completions |
|---|---|---|
| System prompt | top-level `system` | first message, `role: "system"` |
| Response content | `content: [blocks]` | `choices[0].message.content` (string) |
| Why it stopped | `stop_reason` | `finish_reason` |
| Normal stop | `end_turn` | `stop` |
| Truncated | `max_tokens` | `length` |
| Wants tools | `tool_use` | `tool_calls` |
| Input tokens | `input_tokens` | `prompt_tokens` |
| Tool result goes in | `user` message, `tool_result` block | separate message with `role: "tool"` |

(The tool-related rows get a full explanation in the next chapter.)

### Why harnesses normalize

A harness that supports several providers can't have its loop full of
`if provider == "anthropic" … elif provider == "openai" …`. Instead it defines **its own
internal message types** and translates at the edge. omp, which supports 60+ providers,
defines a single stop-reason type that every provider maps into:

```ts
// omp — packages/ai/src/types.ts
export type StopReason = "stop" | "length" | "toolUse" | "error" | "aborted";
```

Five values. The agent loop only ever sees these. Then each provider adapter has a mapping
table. Here's omp's for Anthropic, verbatim:

```ts
// omp — packages/ai/src/providers/anthropic.ts
const ANTHROPIC_STOP_REASONS: Record<string, StopReason> = {
	end_turn: "stop",
	max_tokens: "length",
	// Generation ran into the context window; the content is valid, just truncated.
	model_context_window_exceeded: "length",
	tool_use: "toolUse",
	refusal: "error",
	// Stop is good enough -> resubmit.
	pause_turn: "stop",
	// pause_after_compaction: the summary block is the whole response.
	compaction: "stop",
	stop_sequence: "stop",
	// Content flagged by safety filters (not yet in SDK types).
	sensitive: "error",
};

function mapStopReason(reason: string): StopReason {
	if (Object.hasOwn(ANTHROPIC_STOP_REASONS, reason)) return ANTHROPIC_STOP_REASONS[reason];
	// New stop reasons ship server-side first and arrive after all content
	// streamed: degrade to a normal stop instead of failing the turn.
	reportAnthropicEnvelopeAnomaly(`unhandled stop reason: ${reason}`);
	return "stop";
}
```

Read it slowly. There are three lessons in it:

1. **The internal vocabulary is smaller than any provider's.** Many provider-specific
   reasons collapse into `stop`, `length`, `toolUse`, or `error`. The loop only needs to
   know "what do I do next?", not every nuance.
2. **Notice `"error"` and `"aborted"` in the internal type.** Those aren't Anthropic stop
   reasons at all. They're harness concepts: "the request failed" and "the user pressed
   Ctrl+C". Folding them into the same type lets the loop handle every way a turn can end
   in one place.
3. **Unknown values degrade gracefully.** Providers add new stop reasons without warning.
   Rather than crashing, omp logs an anomaly and treats the unknown value as a normal stop.
   *Be liberal in what you accept* is a recurring theme in production harness code.

Hermes, which is built around the OpenAI-style format internally, does the same thing in the
other direction. It has adapters (`anthropic_adapter.py`, `bedrock_adapter.py`,
`codex_responses_adapter.py`, …) that convert other providers into the shape its loop
expects. Different "home" format, same strategy: **one internal format, translate at the
boundary.** Chapter 7.1 covers provider abstraction in depth.

---

## Part 5: Common gotchas (that harnesses handle for you)

These are small things that cost beginners hours:

- **Sending the assistant message back modified.** If you re-send the model's previous
  message, send it *exactly* as received, especially `thinking` blocks, which carry
  cryptographic signatures that the provider verifies. Hermes has a whole error category,
  `thinking_signature`, for "Anthropic thinking block sig invalid".
- **Empty content.** Some providers reject a message whose content is an empty string or
  empty array. Harnesses filter these out before sending.
- **Forgetting `max_tokens` headroom.** If `max_tokens` is small and the model wants to write
  a large file via a tool call, it gets truncated (`max_tokens` stop) mid-argument.
- **Assuming one block.** `response.content[0].text` works in a tutorial. In an agent, the
  first block might be `thinking` or `tool_use`. Always iterate over blocks by type.

---

## Key takeaways

1. A request is `model` + `max_tokens` + `system` + `messages` (+ `tools`, `stream`, …). A
   response is `content` blocks + `stop_reason` + `usage`.
2. Only two roles exist in messages. **Tool results travel in `user` messages** (Anthropic)
   or `tool` messages (OpenAI).
3. Content is an **array of typed blocks**. One assistant message can mix thinking, text,
   and several tool calls.
4. **`stop_reason` drives the agent loop.** `max_tokens`/`length` means truncated, so never
   execute tool calls from a truncated response.
5. **`usage`** tells you cost and cache health. Most input tokens should be cache reads in a
   long session.
6. Harnesses define a **small internal vocabulary** (omp's five stop reasons) and translate
   every provider into it at the edge.

---

## Check your understanding

1. In the Anthropic format, which role carries a tool result, and why does that make sense
   from the model's perspective?
2. omp's internal `StopReason` includes `"aborted"`. No provider ever returns that. Where
   does it come from, and why put it in the same type?
3. You see a session where every step has ~80,000 `input_tokens` and almost zero
   `cache_read_input_tokens`. What's probably wrong?
4. A response has `stop_reason: "max_tokens"` and its last block is a `tool_use` for `bash`.
   What should the harness do with that tool call?

<details>
<summary>Answers</summary>

1. `user`. To the model, a tool result is new information arriving from outside, exactly
   like something the human typed. The model produced the request (`assistant`), the world
   answered (`user`).
2. The harness creates it when the user cancels. Putting it in the same type means the loop
   has one place that decides "how did this turn end, and what now?", whether the cause was
   the provider or the user.
3. Something is changing the start of the prompt on every request (e.g. a timestamp in the
   system prompt, reordered tools), so the provider's cache never hits.
4. Not run it. The arguments may be truncated JSON. Either discard it (with a placeholder
   result explaining why, see next chapter) or ask the model to continue.

</details>

---

**Next:** [1.3 — Tool calling from first principles](./03-tool-calling.md). The mechanism that
turns a chatbot into an agent.
