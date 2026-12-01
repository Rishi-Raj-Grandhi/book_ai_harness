# Building Coding Agents — A Reader's Textbook

**Audience:** a junior developer who uses Claude Code daily but has never built an agent.
**Goal:** understand how a production coding harness works, well enough to design your own.
**Format:** 8 modules, at most 5 chapters each. Every chapter is one markdown file you can
read in under 30 minutes, and it stands on its own. Code excerpts are copied into the chapter
and explained there, so you never need to open the repo to follow along.

**Source repos used for excerpts:**
- **omp** (oh-my-pi): TypeScript/Bun with Rust natives. The most feature-dense of the three.
- **opencode**: TypeScript. Client/server architecture with a typed SDK.
- **hermes** (hermes-agent): Python. A general agent with a skills and memory learning loop.

Each module ends with an optional **Try it** exercise you can do in Claude Code.

---

## Module 1 — Foundations: what the model actually sees
*Before any harness code: the raw material a harness works with.*
**✅ Written:** [1.1](01-foundations/01-tokens-context-statelessness.md) ·
[1.2](01-foundations/02-messages-api.md) · [1.3](01-foundations/03-tool-calling.md) ·
[1.4](01-foundations/04-streaming.md) · [1.5](01-foundations/05-anatomy-of-a-harness.md)

1. **Tokens, context windows, and statelessness.** Why the model remembers nothing, and
   why every turn re-sends the whole conversation. Cost and latency intuition.
2. **The messages API.** Roles, the system prompt, content blocks, and stop reasons.
   One request and one response, annotated field by field.
3. **Tool calling from first principles.** JSON-schema tool definitions, then `tool_use`,
   then `tool_result`. The model never runs anything; the harness does.
4. **Streaming.** Server-sent events, text and tool-argument deltas, assembling partial
   JSON, and why every harness streams.
5. **Anatomy of a harness.** A labeled map of the parts (loop, tools, context, session,
   permissions, UI, extensions), with where each lives in omp, opencode and hermes.

> Try it: make one raw API call with one tool, by hand, and read the JSON.

## Module 2 — The agent loop
*The heart of every harness: about 50 lines that everything else wraps around.*
**✅ Written:** [2.1](02-agent-loop/01-minimal-loop.md) · [2.2](02-agent-loop/02-when-to-stop.md) ·
[2.3](02-agent-loop/03-when-things-fail.md) · [2.4](02-agent-loop/04-parallel-tool-calls.md) ·
[2.5](02-agent-loop/05-three-loops-compared.md)

1. **The minimal loop.** Call the model, run its tool calls, append the results, repeat.
   Built up step by step, then matched against omp's agent package.
2. **When to stop.** End-of-turn, step limits, user interrupts, and cancellation
   with abort signals cleaned up properly.
3. **When things fail.** Rate limits, overloaded providers, malformed tool arguments and
   tool crashes. What to retry and what to feed back to the model as an error.
4. **Parallel tool calls.** Several tool calls in one response: ordering, concurrency,
   and which tools are safe to run in parallel.
5. **Three loops compared.** omp, opencode and hermes side by side: the same idea and
   different engineering choices, and why.

> Try it: trace one real Claude Code session turn by turn and label each loop iteration.

## Module 3 — Tools: giving the model hands
*Most of a coding agent's quality comes from tool design.*

1. **Designing a tool.** The name, description and schema are prompt engineering. Good
   and bad tool definitions from the repos, and why some work better.
2. **Reading and searching code.** read, grep, glob and list. Paging large files, ignoring
   junk, and truncating output without misleading the model.
3. **Editing files.** Exact string replace vs whole-file write vs patch/diff formats.
   How each one fails, and how omp's edit and diff machinery guards against it.
4. **Running commands.** The shell tool: timeouts, PTYs, background processes,
   streaming output, and killing runaway processes.
5. **Results the model can use.** Error messages that teach, structured output, and
   size limits. How tool output shapes the model's next move.

> Try it: write tool definitions (just the schemas) for a 4-tool agent and critique them.

## Module 4 — Context engineering
*Context is the scarcest resource, and everything competes for it.*

1. **The system prompt of a coding agent.** What goes in (identity, rules, environment,
   tool guidance) and how harnesses assemble it from parts at runtime.
2. **Project context files.** AGENTS.md / CLAUDE.md-style files: discovery, nesting,
   precedence, and rule matching.
3. **Budgeting the window.** Counting tokens, what eats the budget, and techniques for
   keeping tool output, file contents and history lean.
4. **Compaction.** Summarizing long sessions: when to trigger it, what to keep, what to
   drop, and how omp and hermes do it differently.
5. **Prompt caching.** How caching works, why it rewards stable prompt prefixes, and how
   that quietly dictates harness architecture.

> Try it: take a long session and write the compaction summary you'd want; compare it with what a harness produces.

## Module 5 — Sessions, state and memory
*Turning a stateless model into something that remembers.*

1. **The session data model.** Messages, parts and metadata, stored as JSONL vs SQLite.
   How opencode and omp shape this data.
2. **Resume, fork and branch.** Session trees, continuing old work, and exporting and
   sharing a session.
3. **Undo and checkpoints.** Snapshotting file changes so the user can roll back what the
   agent did.
4. **Long-term memory and learning loops.** Memory files, retrieval, and hermes's
   approach of writing skills from experience. What works and what's hype.

> Try it: design (on paper) the schema for a session store with branching and undo.

## Module 6 — Safety and control
*An agent that can run `rm -rf` needs a governor.*

1. **The threat model.** Destructive commands, data leaks, runaway costs, and the model
   being confidently wrong. What actually goes wrong in practice.
2. **Permission systems.** Allow/ask/deny, rule matching, approval modes, and keeping
   prompts rare without making them meaningless.
3. **Sandboxing and isolation.** OS sandboxes, containers, git worktrees, and limits on
   network and filesystem access.
4. **Prompt injection and untrusted content.** When a file, web page or tool result
   contains instructions: defenses and their limits.

> Try it: write a permission policy for your future harness and test it against 20 example commands.

## Module 7 — Extensibility
*How harnesses grow without the core growing.*

1. **Talking to many models.** Provider abstraction: one interface, many APIs. Quirks,
   normalizing tool-call formats, and model capability tables.
2. **MCP.** The Model Context Protocol: servers, transports, lifecycle, and how outside
   tools become first-class tools in the harness.
3. **Skills and slash commands.** Packaged instructions loaded on demand, and why they
   beat stuffing everything into the system prompt.
4. **Hooks and plugins.** Event buses and lifecycle hooks: pre/post tool calls, and
   letting users change behavior without forking the harness.
5. **Subagents and delegation.** Spawning child agents, isolating their context, passing
   results back, and when multi-agent setups are worth the cost.

> Try it: sketch the hook events your harness would expose, and write one hook for an existing harness.

## Module 8 — From loop to product
*Everything around the loop that makes it a tool people use.*

1. **Architecture.** In-process vs client/server (opencode's design), headless/RPC mode,
   SDKs, and why the split matters.
2. **The terminal UI.** Rendering streaming output, diffs and approval prompts; TUI
   frameworks and custom renderers.
3. **Code intelligence.** LSP diagnostics, symbols and debuggers as feedback for the agent,
   and why "the IDE wired in" is a serious advantage.
4. **Evaluating a harness.** Evals, benchmarks, trajectories and regression testing, and
   how to tell whether a change made the agent better.
5. **Capstone: design your own harness.** A decision checklist covering every module,
   with recommended defaults for a first version and a build order.

> Try it: write the design doc for your own harness, which leads straight into building it.

---

**Totals:** 38 chapters, about 19 hours at most.
**Suggested pace:** one module a week, then start building alongside Modules 6–8.
