# 1.1 — Tokens, Context Windows, and Statelessness

> **Module 1 · Foundations: what the model actually sees**
> Reading time: ~20 minutes
> You'll learn: what a token is, what a "context window" really means, why the model
> remembers nothing between calls, and how those three facts shape every design
> decision in a coding harness.

---

## Why start here?

When you use Claude Code, it *feels* like you're talking to something with memory. It
remembers the file it read five minutes ago, the bug you described at the start, and the
plan it made. That feeling is created entirely by the **harness**: the program wrapped
around the model. The model itself remembers nothing.

If you only take one idea from this chapter, take this one:

> **A language model is a function. You give it a block of text (the *context*), it gives
> you back more text. That's all. Everything else (memory, tools, files, "agents") is
> built by the program that decides *what text goes into that block*.**

Every chapter after this one is, in some way, about managing that block of text. So let's
understand its units (tokens), its size limit (the context window), and its biggest quirk
(statelessness).

---

## Part 1: Tokens

### What a token is

Models don't read characters or words. They read **tokens**: chunks of text produced by a
**tokenizer**, a fixed algorithm that splits text into pieces from a vocabulary of tens of
thousands of entries.

Common words are usually one token. Rare words, names, and code get split into several:

```
"The function returns"      →  ["The", " function", " returns"]            3 tokens
"getUserById"               →  ["get", "User", "By", "Id"]                  4 tokens
"    if (x !== undefined) {" →  ["    ", "if", " (", "x", " !==", " undefined", ")", " {"]   ~8 tokens
```

(The exact splits depend on the model's tokenizer. These are illustrative.)

Useful rules of thumb for English prose:

- 1 token ≈ 4 characters ≈ ¾ of a word.
- 1,000 tokens ≈ 750 words ≈ 1.5 pages of text.

**Code is denser in tokens than prose.** Indentation, punctuation, camelCase identifiers,
and long paths all eat tokens. A 500-line TypeScript file can easily be 5,000–8,000 tokens.
That matters a lot once your agent starts reading files.

### Why you should care about tokens

Tokens are the unit of the three things that constrain every harness:

| Constraint | Measured in | Why it matters |
|---|---|---|
| **Capacity** | tokens in the context window | How much the model can "see" at once |
| **Cost** | tokens in + tokens out, per request | Providers bill per token |
| **Latency** | tokens to read + tokens to write | More input = slower first response; output is generated one token at a time |

You'll notice none of those are measured in "messages" or "files". A harness that thinks
in messages instead of tokens will run out of room without warning.

### Counting tokens in practice

There are two ways a harness learns how many tokens it is using:

1. **Ask the provider.** Every API response reports usage: how many input tokens it read
   and how many output tokens it wrote. This is exact, but you only learn it *after* the
   request.
2. **Estimate locally.** Before sending, the harness guesses the size (with a local
   tokenizer, or a crude "characters ÷ 4" rule) so it can decide whether the request will
   fit.

Real harnesses do both. Here's opencode's step loop (the part that runs before every model
call), trimmed to the relevant lines:

```ts
// opencode — packages/core/src/session/runner/llm.ts (trimmed)
while (true) {
  const loaded = initial ?? (yield* prepareContext(sessionID).pipe(Effect.flatMap(context.load)))
  initial = undefined
  const estimate = SessionCompaction.estimatePrompt(loaded)
  const compacted = yield* compaction.compact({ reason: "auto", context: loaded, estimate })
  if (compacted.status === "failed") return yield* new StepFailedError({ error: compacted.error })
  if (compacted.status === "completed") {
    assistantMessageID = SessionMessage.ID.create()
    continue
  }
  // ... build the request and call the model ...
}
```

Don't worry about the `yield*` syntax. opencode uses a library called Effect, and you can
read `yield*` as `await`. What matters is the order of operations:

1. Load the conversation.
2. **Estimate how many tokens it is** (`estimatePrompt`).
3. If it's too big, **compact it** (summarize old parts to free space) and loop again.
4. Only then call the model.

So before *every single model call*, the harness asks: "will this fit?" That is how central
token budgeting is. Compaction gets a whole chapter later (4.4).

---

## Part 2: The context window

### Definition

The **context window** is the maximum number of tokens a model can process in a single
request, **input and output combined**. Modern frontier models have windows in the hundreds
of thousands of tokens, and some offer a million.

Think of it as a whiteboard of fixed size. Every request, the harness writes everything the
model needs onto the whiteboard: instructions, tool descriptions, the conversation so far,
file contents. Then the model writes its answer in the space that's left.

```
┌──────────────────────── context window (e.g. 200K tokens) ──────────────────────────┐
│ system prompt │ tool definitions │ conversation history + tool results │ │ output │
│   ~3-15K      │    ~5-20K        │        grows every turn ──────────► │ │ (≤ max │
│               │                  │                                     │ │ tokens)│
└──────────────────────────────────────────────────────────────────────────────────────┘
```

Two separate limits are in play:

- **Context window**: the total size of the whiteboard.
- **Max output tokens**: a cap you set per request (`max_tokens`) on how much the model may
  write. The model stops when it hits this, even mid-sentence. That's a stop reason called
  `max_tokens`, which you'll meet in the next chapter.

### What fills the window in a coding agent

Here's a realistic breakdown for a coding session after 30 minutes of work:

| Part | Typical size | Notes |
|---|---|---|
| System prompt | 3K–15K | Identity, rules, environment info, tool usage guidance |
| Tool definitions | 5K–20K | Every tool's name, description, and JSON schema, **sent on every request** |
| Project instructions (`CLAUDE.md`, `AGENTS.md`) | 1K–10K | Loaded at session start |
| Conversation history | grows | Your messages, the model's replies |
| **Tool results** | **grows fast** | File contents, grep output, test logs. Usually the biggest consumer. |

Notice the last row. A single `cat` of a large file or an unfiltered test run can dump 20K
tokens into the window in one step. That's why good harnesses truncate tool output
aggressively (Module 3), and why "read the whole repo into context" is never the answer.

### What happens when the window is full

If the input is larger than the window allows, the provider **rejects the request**. You get
an error, not a degraded answer. A harness must handle this. Look at the opencode code above
again: it estimates and compacts *before* sending. It also has a recovery path for when the
estimate was wrong and the provider still says "too long":

```ts
// opencode — packages/core/src/session/runner/step.ts (trimmed)
if (
  !publisher.record().outputStarted &&
  isContextOverflowFailure(streamFailure) &&
  (yield* restore(input.recoverOverflow))
) {
  yield* Effect.logWarning("provider rejected the request as too long; compacting", { ... })
  return Outcome.Compacted()
}
```

In plain words: "If the provider rejected the request for being too long, and we haven't
started showing output yet, compact the history and try again."

Hermes has the same idea. Its error classifier has a dedicated category, with the recovery
strategy written in the comment:

```python
# hermes — agent/error_classifier.py (one line from the FailoverReason enum)
context_overflow = "context_overflow"  # Context too large — compress, not failover
```

"Compress, not failover" means: don't switch to a different model or retry the same request.
The request itself is the problem, so shrink it.

### Bigger windows don't remove the problem

You might think a million-token window solves everything. It doesn't, for three reasons:

1. **Cost scales with what you send.** Every request re-sends the whole context (see Part 3).
   A full million-token window, re-sent on every step of a 50-step task, is very expensive.
2. **Latency scales with what you send.** The model has to read every input token before
   writing the first output token.
3. **Attention degrades.** Models are measurably worse at using information buried in the
   middle of a huge context than information near the start or end. More context isn't
   automatically better context.

The discipline of putting *the right* tokens in the window, not *the most* tokens, is called
**context engineering**. It's Module 4.

---

## Part 3: Statelessness

### The model remembers nothing

This is the part that surprises most people. When you call a model API:

- There is no session on the server that remembers your last message. (Some providers offer
  optional server-side conversation state, but the core mechanism is still "send the
  history".)
- The model's weights don't change because you talked to it.
- Each request is independent. The model sees only what is in *that* request.

So how does a chat "remember"? **The client re-sends the entire conversation every time.**

### Watching the payload grow

Let's trace a three-turn conversation. Each box is **one HTTP request** the harness sends.

**Turn 1.** You say "What's in main.py?"

```
REQUEST 1
  system:   "You are a coding assistant..."
  messages: [
    user:      "What's in main.py?"
  ]
```

The model can't read files, so it asks the harness to do it (a tool call, covered in 1.3).
The harness reads the file and sends the result back:

```
REQUEST 2
  system:   "You are a coding assistant..."
  messages: [
    user:      "What's in main.py?"
    assistant: [tool call: read_file("main.py")]
    user:      [tool result: "import sys\n\ndef main():\n ... (2,000 tokens of code)"]
  ]
```

The model answers: "It's a CLI entry point that…". **Turn 2.** You say "Add a --verbose flag."

```
REQUEST 3
  system:   "You are a coding assistant..."
  messages: [
    user:      "What's in main.py?"
    assistant: [tool call: read_file("main.py")]
    user:      [tool result: 2,000 tokens of code]
    assistant: "It's a CLI entry point that..."
    user:      "Add a --verbose flag."
  ]
```

Look at what happened: **the file contents from request 2 are sent again in request 3**, and
will be sent again in request 4, 5, 6… until something removes them. The model "remembers"
the file only because the harness keeps pasting it back in.

### Consequence 1: cost grows faster than you'd think

If every step adds roughly the same number of tokens, the *input* of step N is proportional
to N. Total tokens processed over a session of N steps is proportional to
1 + 2 + 3 + … + N ≈ N²/2. **Quadratic.** A 100-step agentic task processes about 50 times
more input tokens than you'd guess by looking at the final transcript size.

This is why **prompt caching** exists. Providers can cache the processed form of a prompt
prefix they've seen recently, and charge much less to re-read it. Because the conversation
only grows at the end, everything before the new message is an identical prefix, which is
exactly what caching rewards. Caching is so economically important that it quietly shapes
harness architecture. You'll see comments like this all over production code:

```ts
// opencode — packages/core/src/session/runner/llm.ts
// Keep tool definitions on the final Step to preserve the provider's cached prefix.
toolChoice: stepLimitReached ? "none" : undefined,
```

When opencode wants to stop the model from using tools, it *doesn't* remove the tool
definitions. That would change the prefix and lose the cache. It keeps them and sets
`toolChoice: "none"` instead. Chapter 4.5 covers this properly.

### Consequence 2: the harness owns the memory

Since the model is stateless, **the transcript stored by the harness is the single source of
truth.** That has big implications:

- **Persistence** is a harness job. If the process crashes and the transcript wasn't saved,
  the session is gone. (Module 5: sessions.)
- **Editing history is possible.** The harness can remove, summarize, or rewrite old
  messages before sending. The model will never know. This is how compaction works. It's
  also a responsibility, because you can confuse the model by rewriting history badly.
- **Resume and fork are trivial in principle.** To resume a session, reload the transcript
  and send it. To fork, copy it. There's no hidden server state to reconstruct.

opencode takes this idea to its logical end. Its contributor guide states a rule for the
session core:

> Each step is one explicit `llm.stream` call that continues from reloaded history. Do not
> add an in-memory tool loop.

In other words, opencode doesn't even trust its *own process memory* as the source of
truth. Before each model call it reloads the conversation from its database. If the process
dies mid-task, the next process can pick up exactly where it left off. That's statelessness
embraced as a design principle.

### Consequence 3: the model is (mostly) a pure function, but not deterministic

Because the model sees only what's in the request, you can think of it as:

```
next_message = model(system_prompt, tools, messages)
```

That's a powerful mental model for debugging. If the agent did something dumb, **look at
exactly what was sent**. Nine times out of ten, the answer is in the context: a misleading
tool result, a missing instruction, a truncated file.

But it's not *deterministic*. Models **sample**: they pick each next token with some
randomness (controlled by a setting called *temperature*). The same input can produce
different outputs. Your harness must handle variability: sometimes the model calls a tool
correctly, sometimes it misspells the tool name, sometimes it produces malformed JSON. You'll
see a lot of defensive code in Module 2 that exists only because of this.

---

## Part 4: Putting it together. What the model actually "sees"

Let's make the full picture concrete. When Claude Code (or omp, or opencode, or hermes)
sends a request mid-task, the model receives exactly this and nothing else:

```
┌─────────────────────────────────────────────────────────────────┐
│ SYSTEM PROMPT                                                   │
│   who you are, rules, OS/cwd/date, how to use tools,            │
│   contents of CLAUDE.md / AGENTS.md                             │
├─────────────────────────────────────────────────────────────────┤
│ TOOL DEFINITIONS                                                │
│   read_file(path, offset, limit): "Read a text file..."        │
│   bash(command, timeout): "Run a shell command..."              │
│   edit(path, old, new): "Replace exact text..."                 │
│   ... (maybe 10-40 tools)                                       │
├─────────────────────────────────────────────────────────────────┤
│ MESSAGES (the whole conversation, oldest first)                 │
│   user: "fix the failing test in auth.test.ts"                  │
│   assistant: [calls bash("npm test auth")]                      │
│   user: [result: "FAIL ... expected 200 got 401 ..."]           │
│   assistant: [calls read_file("src/auth.ts")]                   │
│   user: [result: "1|import ... 2|export function ..."]          │
│   ...                                                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    model generates next message
```

The model doesn't see your screen, your file system, your git history, or anything else,
unless the harness put it into one of those three boxes. **The quality of an agent is mostly
the quality of what the harness puts in those boxes.**

---

## Key takeaways

1. **Tokens** are the unit of capacity, cost, and latency. Code is token-dense.
2. The **context window** is a fixed-size whiteboard shared by input and output. Overflow is
   a hard error, so harnesses estimate before sending and compact when needed.
3. The model is **stateless**. The harness re-sends the entire conversation on every request,
   which makes cost grow roughly quadratically over a long task. Prompt caching is the
   counter-measure, and it constrains design ("don't change the prefix").
4. **The harness owns memory.** Persistence, editing history, resuming, and forking are all
   harness features built on the transcript.
5. Debug agents by **reading exactly what was sent**. The model is a function of its context.

---

## Check your understanding

1. Your agent read a 6,000-token file at step 3. Nothing removed it. How many times has the
   model "read" that file by step 20?
2. Why does opencode set `toolChoice: "none"` instead of just deleting the tools from the
   request when it wants the model to stop using tools?
3. A teammate says "let's switch to the 1M-context model so we never need compaction." Give
   two reasons that's not enough.
4. The agent keeps editing the wrong file. Based on this chapter, what's the first thing you
   should look at?

<details>
<summary>Answers</summary>

1. 18 times: once per request from step 3 through step 20 (assuming one request per step).
2. Removing tool definitions changes the request prefix, which invalidates the provider's
   prompt cache, so the whole context would be billed and processed at full price again.
   `toolChoice: "none"` keeps the prefix byte-identical.
3. Any two of: cost (every step re-sends the whole context), latency (more input = slower
   first token), attention degradation (models use mid-context info less reliably). Also,
   sessions can still outgrow 1M tokens.
4. The exact context that was sent: what tool results and instructions did the model see
   right before it picked that file? A misleading search result or a stale file read is the
   usual culprit.

</details>

---

**Next:** [1.2 — The Messages API](./02-messages-api.md). We'll open up a real request and
response and label every field.
