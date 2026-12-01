# 1.3 — Tool Calling from First Principles

> **Module 1 · Foundations: what the model actually sees**
> Reading time: ~25 minutes
> You'll learn: how a model "uses" a tool when it can only produce text, the exact JSON
> of a full tool round-trip, the pairing rule every harness must obey, how errors are
> reported back, and how to control whether the model calls tools at all.

---

## The trick behind every agent

A language model can only do one thing: produce text. It can't open files, run commands, or
browse the web. So how does Claude Code edit your code?

The answer is a contract between the model and the harness:

1. The harness tells the model: *"These tools exist. Here's what each one does and what
   arguments it takes."*
2. When the model wants to use one, it outputs a **structured request**: "call `read_file`
   with `{"path": "main.py"}`." Then it stops.
3. The **harness** (not the model) actually runs the tool.
4. The harness sends the result back in the next request.
5. The model reads the result and continues: maybe another tool call, maybe a final answer.

> **The model never executes anything. It only asks.** Every safety question in agent design
> ("what if it runs `rm -rf /`?") is really a question about what the *harness* agrees to do
> when asked.

That's the whole mechanism. "Agent" just means "this request/run/respond cycle runs in a
loop". The loop is Module 2. This chapter is about one turn of it, in full detail.

---

## Part 1: Defining a tool

A tool definition has three parts:

```json
{
  "name": "read_file",
  "description": "Read a text file and return its contents with line numbers.",
  "input_schema": {
    "type": "object",
    "properties": {
      "path": { "type": "string", "description": "Path to the file, relative to the project root" },
      "offset": { "type": "integer", "description": "First line to read (1-based). Default 1." },
      "limit": { "type": "integer", "description": "Max lines to read. Default 2000." }
    },
    "required": ["path"]
  }
}
```

| Part | What it is | Who reads it |
|---|---|---|
| `name` | Identifier the model uses to call the tool | The model (to call), the harness (to dispatch) |
| `description` | Natural-language explanation of what it does and when to use it | **The model**, and this is the part that matters most |
| `input_schema` | A **JSON Schema** describing the arguments | The model (to format args), the harness (to validate) |

**JSON Schema** is a standard way to describe the shape of JSON data: which fields exist, their
types, which are required. You'll see it everywhere in harness code. You don't need to master
it, just recognize `type`, `properties`, `required`, `description`, `enum`, and `default`.

(OpenAI-style APIs use the same idea with slightly different wrapping: `{"type": "function",
"function": {"name", "description", "parameters"}}`. Here `parameters` plays the role of
`input_schema`.)

### Descriptions are instructions

Here's a real tool definition from hermes, its `read_file` tool, verbatim (minus code
comments):

```python
# hermes — tools/file_tools.py
READ_FILE_SCHEMA = {
    "name": "read_file",
    "description": "Read a text file with line numbers and pagination, or list a directory. Use this instead of cat/head/tail/ls in terminal. Output format: 'LINE_NUM|CONTENT'. Reads exceeding ~100K characters are truncated on a line boundary and return a next_offset; continue with offset to read the rest. Documents auto-extract to readable text: .ipynb, Office (.docx/.xlsx/.pptx and legacy .doc/.ppt/.xls), PDF (text layer), OpenDocument, RTF, EPUB, SQLite (.db/.sqlite: schema, row counts, first rows). Cannot read images/binary — use vision_analyze for images.",
    "parameters": {
        "type": "object",
        "properties": {
            "path": {"type": "string", "description": "File to read, or a directory to list with each entry's type and size (absolute, relative, or ~/path)"},
            "offset": {"type": "integer", "description": "Line number to start reading from (1-indexed, default: 1); negative reads the last N lines", "default": 1},
            "limit": {"type": "integer", "description": "Maximum number of lines to read (default: 2000, max: 2000). Reads are additionally capped at a ~100K-character budget with a next_offset continuation.", "default": DEFAULT_READ_LIMIT, "maximum": 2000}
        },
        "required": ["path"]
    }
}
```

Look at what the description is doing. It isn't just "reads a file". It:

- **Redirects behavior:** "Use this instead of cat/head/tail/ls in terminal." Without this,
  models often shell out to `cat`, which bypasses the tool's truncation and line numbering.
- **Explains the output format** (`LINE_NUM|CONTENT`), so the model can parse what it gets
  back and refer to specific lines later.
- **Explains a limit and how to work around it:** "truncated … return a next_offset;
  continue with offset." The model now knows how to page through big files.
- **Points elsewhere for things it can't do:** "use vision_analyze for images."

Every sentence prevents a mistake someone saw in practice. **Tool descriptions are prompt
engineering.** They're part of the context, sent on every request, and they shape behavior
as much as the system prompt does. Chapter 3.1 is entirely about writing them well.

Now compare opencode's `read` tool description, built from a list of sentences:

```ts
// opencode — packages/core/src/tool/plugin/read.ts (non-codemode branch)
[
  "Read the contents of a file or directory. Supports text files, images, and PDFs.",
  "Each text line is prefixed by its 1-based line number as <line>: <content>. The prefix is for reference and is not part of the file content. Directory entries are returned one per line.",
  "Use offset and limit to read large files or directories in sections. Prefer one larger read over many small slices, and use grep to find specific content in large files.",
].join(" ")
```

Same tool, independently designed, and it lands on the same lessons: explain the line-number
prefix (and that it's *not* part of the file, because otherwise models copy it into edits),
explain paging, and steer toward efficient behavior ("prefer one larger read over many small
slices").

---

## Part 2: A complete round-trip, byte by byte

Let's walk one tool call end to end in the Anthropic format. The user asks: *"How many lines
is main.py?"* and we give the model one tool.

### Step 1: the harness sends the tools with the request

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 1024,
  "tools": [
    {
      "name": "read_file",
      "description": "Read a text file and return its contents with line numbers.",
      "input_schema": {
        "type": "object",
        "properties": { "path": { "type": "string" } },
        "required": ["path"]
      }
    }
  ],
  "messages": [
    { "role": "user", "content": "How many lines is main.py?" }
  ]
}
```

### Step 2: the model responds with a tool call

```json
{
  "role": "assistant",
  "content": [
    { "type": "text", "text": "I'll read the file to count its lines." },
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "read_file",
      "input": { "path": "main.py" }
    }
  ],
  "stop_reason": "tool_use"
}
```

Three things to notice:

1. `stop_reason` is **`tool_use`**. The model has paused, waiting for the harness.
2. The `tool_use` block has an **`id`**. This ID is how the result gets matched back to the
   request. It's critical.
3. The `input` is **already-parsed JSON** matching the schema. (In OpenAI's format,
   arguments arrive as a JSON *string* you have to parse yourself, which is one more place
   for things to go wrong.)

### Step 3: the harness runs the tool

This is ordinary code. Nothing to do with AI:

```python
def read_file(path: str) -> str:
    with open(path) as f:
        lines = f.readlines()
    return "".join(f"{i+1}|{line}" for i, line in enumerate(lines))

result = read_file("main.py")   # "1|import sys\n2|\n3|def main():\n ... 42|    main()\n"
```

### Step 4: the harness sends the result back

The harness sends the **whole conversation** (statelessness!), with two new messages
appended: the model's assistant message exactly as received, then a user message containing a
`tool_result` block:

```json
{
  "model": "claude-sonnet-5-5",
  "max_tokens": 1024,
  "tools": [ ...same as before... ],
  "messages": [
    { "role": "user", "content": "How many lines is main.py?" },
    {
      "role": "assistant",
      "content": [
        { "type": "text", "text": "I'll read the file to count its lines." },
        { "type": "tool_use", "id": "toolu_01A09q90qw90lq917835lq9", "name": "read_file", "input": { "path": "main.py" } }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
          "content": "1|import sys\n2|\n3|def main():\n...\n42|    main()\n"
        }
      ]
    }
  ]
}
```

`tool_use_id` must equal the `id` from step 2. That's the link.

### Step 5: the model answers

```json
{
  "role": "assistant",
  "content": [ { "type": "text", "text": "main.py is 42 lines long." } ],
  "stop_reason": "end_turn"
}
```

`end_turn`: done. The harness shows the answer and waits for the user.

**That is a complete agent turn.** Everything in the rest of this book is elaboration: more
tools, more steps, better descriptions, smarter context, safety checks, persistence, UI. The
skeleton never changes.

---

## Part 3: The pairing rule

Providers enforce a strict invariant:

> **Every `tool_use` block in an assistant message must have a matching `tool_result` (same
> ID) in the very next user message. No exceptions, no extra messages in between.**

Break it, and the next request is rejected with a 400 error. This sounds easy, but think
about all the ways a tool call might *not* produce a result:

- The user pressed Ctrl+C while the tool was running.
- The tool crashed.
- The model named a tool that doesn't exist.
- The response was truncated (`max_tokens`) so the call is incomplete and you refuse to run it.
- The harness's permission system blocked the call.
- The process died mid-tool and the session is being resumed later.

In **every** one of these cases the harness must still produce a `tool_result` for each
`tool_use`. It usually does this by creating a placeholder that explains what happened. Here's
omp's handling when a turn ends in error or abort, verbatim except for a trimmed condition:

```ts
// omp — packages/agent/src/agent-loop.ts (trimmed)
if (message.stopReason === "error" || message.stopReason === "aborted") {
	// Create placeholder tool results for any tool calls in the aborted message
	// This maintains the tool_use/tool_result pairing that the API requires
	const toolCalls = message.content.filter(c => c.type === "toolCall" /* ... */);
	// ...
	for (const toolCall of toolCalls) {
		const errorMessage = toolCallAbortMessages?.[toolCall.id] ?? message.errorMessage;
		const result = createAbortedToolResult(toolCall, stream, message.stopReason, errorMessage);
		currentContext.messages.push(result);
		newMessages.push(result);
		toolResults.push(result);
		// ...
	}
	// ... end the turn ...
}
```

The comment says it all: *"This maintains the tool_use/tool_result pairing that the API
requires."* You'll find code like this in every harness. opencode has a named constant for one
of these cases:

```ts
// opencode — packages/core/src/session/runner/step.ts
const TOOLS_INTERRUPTED = { type: "aborted", message: "Tool execution interrupted" } as const
const RESULT_MISSING = { type: "tool.result-missing", message: "Provider did not return a tool result" } as const
```

…and later, after a step, it "fails" any tool call that never got settled, so none is left
unpaired:

```ts
if (toolFailure) yield* publisher.failUnsettledTools(toolFailure)
```

**Design lesson:** in your own harness, make "every tool call gets exactly one result" an
invariant enforced in *one* place, not something each code path has to remember.

---

## Part 4: When things go wrong, tell the model

What should happen if the model asks to read a file that doesn't exist?

**Wrong answer:** crash, or stop the loop and show the user an error.
**Right answer:** return the error **to the model** as the tool result, so it can adapt.

The Anthropic format has a flag for this:

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
  "is_error": true,
  "content": "File not found: mian.py. Did you mean main.py?"
}
```

The model sees the error, realizes it made a typo, and calls `read_file("main.py")`. This
self-correction is one of the most valuable behaviors in an agent, and it only works if
errors are **informative**. Compare:

| Error message | What the model does next |
|---|---|
| `Error` | Guesses, often retries the same thing |
| `ENOENT` | Probably figures it out |
| `File not found: mian.py. Did you mean main.py?` | Fixes it immediately |

omp goes to impressive lengths here. When the model calls a tool name that doesn't exist, it
searches for close matches and suggests them:

```ts
// omp — packages/agent/src/agent-loop.ts
/**
 * `Tool <name> not found`, plus a suggestion when the session holds a plausible
 * intended target. Exact wording is not a contract; the model reads it.
 */
function formatToolNotFoundMessage(
	name: string,
	tools: ReadonlyArray<Pick<AgentTool, "name" | "customWireName">> | undefined,
	fallbackNames?: Iterable<string>,
): string {
	const suggestions = suggestToolNames(name, tools, fallbackNames);
	if (suggestions.length === 0) return `Tool ${name} not found`;
	if (suggestions.length === 1) return `Tool ${name} not found. Did you mean ${suggestions[0]}?`;
	return `Tool ${name} not found. Closest available: ${suggestions.slice(0, MAX_TOOL_NAME_SUGGESTIONS).join(", ")}`;
}
```

Note the doc comment: *"Exact wording is not a contract; the model reads it."* The audience
for this string is the model, not a human or another program. That's a new kind of
user-facing text you'll be writing as a harness author.

Hermes handles the same problem. When the model invents a tool name, hermes returns an error
result and lets the model self-correct, but it counts the strikes:

```python
# hermes — agent/turn_tool_validation.py (trimmed)
elif invalid_tool_calls:
    agent._invalid_tool_retries += 1
    # Return helpful error to model — model can agent-correct next turn
    invalid_preview = _preview_name(invalid_tool_calls[0])
    agent._buffer_vprint(f"⚠️  Unknown tool '{invalid_preview}' — sending error to model for agent-correction ({agent._invalid_tool_retries}/3)")

    if agent._invalid_tool_retries >= 3:
        # ... give up: end the turn as "partial" ...
```

That's two lessons in one: **feed errors back so the model can fix itself**, and **cap the
retries so a confused model can't loop forever.**

---

## Part 5: Several tool calls at once

A single assistant message can contain **multiple** `tool_use` blocks:

```json
{
  "role": "assistant",
  "content": [
    { "type": "text", "text": "Let me look at both files." },
    { "type": "tool_use", "id": "toolu_A", "name": "read_file", "input": { "path": "src/auth.ts" } },
    { "type": "tool_use", "id": "toolu_B", "name": "read_file", "input": { "path": "src/auth.test.ts" } }
  ],
  "stop_reason": "tool_use"
}
```

The harness must return **all** results in the next user message, one `tool_result` per ID:

```json
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_A", "content": "1|export function login..." },
    { "type": "tool_result", "tool_use_id": "toolu_B", "content": "1|import { login }..." }
  ]
}
```

This is a big speed win, because two file reads can happen at the same time instead of across
two round-trips. But it raises real questions: *can* these run in parallel? What if the
first is `write_file` and the second is `read_file` on the same path? Chapter 2.4 is about
exactly this, and you'll see that omp and hermes give careful, different answers.

---

## Part 6: Controlling tool use with `tool_choice`

Sometimes the harness needs to steer *whether* the model calls tools. That's `tool_choice`:

| `tool_choice` | Meaning |
|---|---|
| `{"type": "auto"}` | Default. The model decides. |
| `{"type": "any"}` | The model **must** call some tool. |
| `{"type": "tool", "name": "X"}` | The model **must** call tool X. |
| `{"type": "none"}` | The model must **not** call tools (but definitions stay in the context). |

Real uses:

- **Forcing structured output.** Want JSON matching a schema? Define a tool whose schema *is*
  that format and force it. The `input` you get back is your structured data.
- **Ending a runaway task.** opencode, when an agent exceeds its step limit, sends one last
  request with `toolChoice: "none"` and an instruction to summarize:

```ts
// opencode — packages/core/src/session/runner/llm.ts (trimmed)
messages: stepLimitReached
  ? [...transcript.messages, Message.assistant(MAX_STEPS_PROMPT)]
  : transcript.messages,
// Keep tool definitions on the final Step to preserve the provider's cached prefix.
toolChoice: stepLimitReached ? "none" : undefined,
```

And the harness double-checks on its side, because a request setting is not a guarantee
it'll trust blindly:

```ts
// opencode — packages/core/src/session/runner/step.ts
const executeTool = (call: ToolCall, cancel: Cancel) => {
  if (input.prepared.request.toolChoice?.type === "none")
    return new Tool.Error({ message: "Tools are disabled after the maximum agent steps" })
  // ...
}
```

That's **defense in depth**: ask the model not to do something *and* enforce it in code.
You'll see this pattern constantly in the safety module.

---

## Part 7: The harness's internal tool-call type

Just as harnesses normalize stop reasons (chapter 1.2), they normalize tool calls. Here's
omp's internal representation, trimmed to the essential fields:

```ts
// omp — packages/ai/src/types.ts (trimmed)
export interface ToolCall {
	type: "toolCall";
	id: string;
	name: string;
	arguments: Record<string, unknown>;
	// ... plus optional provider-specific fields (signatures, wire names, metadata)
}
```

`id`, `name`, `arguments`. Whether the call came from Anthropic's `tool_use` block, OpenAI's
`tool_calls[].function` (with its JSON *string* arguments), or Google's format, by the time
it reaches omp's loop it looks like this. The trimmed fields are where provider quirks hide.
For example, there's a `customWireName` for when OpenAI sends a call under a different name
than the one the harness registered.

The *tool* side has a richer type. omp's `AgentTool` extends the basic definition with
harness-only behavior: a display label, a concurrency mode, whether it can be interrupted.
Here's a peek, heavily trimmed:

```ts
// omp — packages/agent/src/types.ts (heavily trimmed)
export interface AgentTool<TParameters extends TSchema = TSchema, TDetails = any, TTheme = unknown>
	extends Tool<TParameters> {
	// A human-readable label for the tool to be displayed in UI
	label: string;
	/**
	 * Concurrency mode for tool scheduling when multiple calls are in one turn.
	 * - "shared": can run alongside other shared tools (default)
	 * - "exclusive": runs alone; other tools wait until it finishes
	 */
	concurrency?: "shared" | "exclusive" | ((args: Partial<Static<TParameters>>) => "shared" | "exclusive");
	// ... interruptible, approval, intent, etc.
}
```

This split is worth internalizing:

- **What the model sees**: `name`, `description`, `input_schema`. Nothing else.
- **What the harness knows**: everything else. How to display it, whether it's safe to run in
  parallel, whether it needs user approval, how to cancel it.

---

## Key takeaways

1. **The model only asks; the harness executes.** A tool call is structured text plus a
   `tool_use` stop reason.
2. A tool definition is `name` + `description` + JSON Schema. **The description is a prompt**:
   it steers behavior, explains output formats, and prevents known mistakes.
3. A round-trip is: assistant `tool_use` (with an `id`), then user `tool_result` (with the
   matching `tool_use_id`), then the model continues.
4. **Pairing rule:** every `tool_use` needs exactly one `tool_result` in the next message,
   even when the call was cancelled, blocked, or invalid. Enforce it in one place.
5. **Errors go back to the model** as tool results, and the more helpful the message, the
   better it self-corrects. Cap retries.
6. `tool_choice` lets the harness force or forbid tool use. Enforce important constraints in
   code too.

---

## Check your understanding

1. The model emits two `tool_use` blocks. Your permission system blocks the second one. What
   must the next user message contain?
2. Why does opencode's `read` description bother saying the line-number prefix "is not part of
   the file content"?
3. What's the difference between the tool's `description` and omp's `label` field? Who reads
   each?
4. You want the model to return a bug report as JSON with fields `severity`, `file`, and
   `summary`. How could you use tools to guarantee the shape?

<details>
<summary>Answers</summary>

1. Two `tool_result` blocks: the real result for the first call, and a result for the second
   (likely `is_error: true`) saying it was blocked and why.
2. Because models copy what they see. Without the note, a model might include `12: ` prefixes
   when it later writes an edit, corrupting the file.
3. `description` is sent to the **model** to decide when/how to call it. `label` is shown to
   the **human** in the UI, and the model never sees it.
4. Define a tool (e.g. `report_bug`) whose `input_schema` has those three required fields, and
   force it with `tool_choice: {"type": "tool", "name": "report_bug"}`. The call's `input` is
   your structured JSON.

</details>

---

**Next:** [1.4 — Streaming](./04-streaming.md). Responses don't arrive all at once, and tool
calls arrive in fragments.
