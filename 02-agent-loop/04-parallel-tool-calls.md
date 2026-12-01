# 2.4 — Parallel Tool Calls

> **Module 2 · The agent loop**
> Reading time: ~25 minutes
> You'll learn: why running tool calls in parallel matters, exactly what can go wrong,
> and three real strategies for deciding what's safe to run together: omp's
> shared/exclusive scheduler, hermes's path-aware batch planner, and opencode's
> start-as-they-stream approach.

---

## The opportunity

Models often ask for several things in one response:

```
assistant: "Let me look at the relevant files."
  tool_use A: read_file("src/auth.ts")
  tool_use B: read_file("src/auth.test.ts")
  tool_use C: grep("validateToken", "src/")
  tool_use D: read_file("package.json")
```

Our loop from 2.1 runs them one after another. If each takes 200ms, that's 800ms. Run in
parallel, it's ~200ms. For network-bound tools (web fetches, MCP servers, subagents), the
difference can be tens of seconds per step, and an agent takes many steps.

So: run everything in parallel? Unfortunately, no.

---

## Part 1: What goes wrong

### Hazard 1: read-after-write

```
tool_use A: write_file("config.json", "{...new...}")
tool_use B: read_file("config.json")
```

The model wrote these in order and *expects* B to see A's result. Run in parallel, B might
read the old file, or a half-written one. The model then reasons from wrong information.

### Hazard 2: write-write conflicts

```
tool_use A: edit("app.py", old="x = 1", new="x = 2")
tool_use B: edit("app.py", old="y = 1", new="y = 2")
```

Both read the file, apply their change, and write it back. Whichever finishes second
overwrites the other's edit. That's a classic **lost update**. Each tool reports success, and
one change silently vanishes.

### Hazard 3: shell commands are opaque

```
tool_use A: bash("npm install")
tool_use B: bash("npm test")
```

The harness can't easily know what a shell command touches. `npm test` needs `npm install` to
have finished. A general-purpose shell is a full programming language, so in general you
**can't** determine its effects by looking at it.

### Hazard 4: interactive tools

```
tool_use A: ask_user("Which database should I use?")
tool_use B: ask_user("Should I add tests?")
```

Two prompts at once is confusing for the human, and many UIs can only show one. Anything that
talks to the user should run alone.

### Hazard 5: result order

The provider needs one result per call ID, and the model will read them in the order they
appear. If results arrive in completion order (C, A, D, B), the transcript is harder to follow
and can differ from run to run. Most harnesses **record results in the order the calls were
made**, whatever order they finished in.

### The goal

> Run calls in parallel **only when the outcome is the same as running them in order.**

That's the definition of a correct parallel scheduler: **observationally equivalent to
sequential execution, just faster.** Let's see three ways to achieve it.

---

## Part 2: omp. Each tool declares its concurrency

omp's approach: every tool declares a **concurrency mode**, and a small scheduler respects it.

From the tool type (chapter 1.3):

```ts
// omp — packages/agent/src/types.ts (comment on AgentTool.concurrency)
/**
 * Concurrency mode for tool scheduling when multiple calls are in one turn.
 * - "shared": can run alongside other shared tools (default)
 * - "exclusive": runs alone; other tools wait until it finishes
 * - function: resolved per call from the (raw, pre-validation) arguments
 */
concurrency?: "shared" | "exclusive" | ((args: Partial<Static<TParameters>>) => "shared" | "exclusive");
```

The "function" option is clever: concurrency can depend on the **arguments**. A tool could be
`shared` for read-only operations and `exclusive` for mutating ones, decided per call.

The resolver handles failure safely:

```ts
// omp — packages/agent/src/agent-loop.ts
/**
 * A tool's batch concurrency for one call: an unset mode is shared, and a
 * throwing per-call resolver is exclusive — the ordering that cannot race —
 * rather than taking down the whole batch.
 */
export function resolveToolConcurrency(
	tool: AgentTool<any, any, any> | undefined,
	args: Record<string, unknown>,
): "shared" | "exclusive" {
	const mode = tool?.concurrency;
	if (typeof mode !== "function") return mode ?? "shared";
	try {
		return mode(args);
	} catch {
		return "exclusive";
	}
}
```

*"A throwing per-call resolver is exclusive — the ordering that cannot race."* When in doubt,
fall back to the safe choice. This **fail-safe default** is a principle you'll use constantly
in safety-related code.

### The scheduler

Here's the scheduling loop from `executeToolCalls`, verbatim except for a trimmed comment and
a trimmed approval check:

```ts
// omp — packages/agent/src/agent-loop.ts, executeToolCalls (trimmed)
let lastExclusive: Promise<void> = Promise.resolve();
let sharedTasks: Promise<void>[] = [];
let sharedEffects: Promise<void>[] = [];
const tasks: Promise<void>[] = [];

for (let index = 0; index < records.length; index++) {
	const record = records[index];
	const concurrency = resolveToolConcurrency(record.tool, record.args);
	const start = concurrency === "exclusive" ? Promise.all([lastExclusive, ...sharedTasks]) : lastExclusive;
	const earlierEffectsSettled =
		concurrency === "shared" && sharedEffects.length > 0
			? Promise.allSettled(sharedEffects).then(() => undefined)
			: undefined;
	const task = start.then(async () => {
		try {
			await runTool(record, index, earlierEffectsSettled);
		} finally {
			refreshPauseState();
		}
	});
	tasks.push(task);
	if (concurrency === "exclusive") {
		lastExclusive = task;
		sharedTasks = [];
		sharedEffects = [];
	} else {
		sharedTasks.push(task);
		// ... work out this call's approval tier ("read" or not) ...
		if (tier !== "read") sharedEffects.push(task);
	}
}
await Promise.allSettled(tasks);
```

This is compact, so let's trace it carefully. The scheduler doesn't run anything itself. It
**chains promises** so that each task starts only when the right earlier tasks are done.

- `lastExclusive`: the most recent exclusive task (initially an already-resolved promise).
- `sharedTasks`: shared tasks started since that exclusive task.

The rules:

- A **shared** call starts when `lastExclusive` finishes. It runs alongside other shared calls.
- An **exclusive** call starts when `lastExclusive` **and every shared call since it** finish.
  It then becomes the new `lastExclusive`, and the shared list resets.

Let's trace a batch: `read A` (shared), `read B` (shared), `bash C` (exclusive), `read D`
(shared), `read E` (shared).

```
time ──────────────────────────────────────────────────────►

read A  ████
read B  ██████
bash C        ░░░░░░░░██████████          (waits for A, B, then runs alone)
read D                          ████      (waits for C)
read E                          ██████    (waits for C, runs alongside D)
```

That's a **reader/writer barrier pattern**: shared calls flow freely between exclusive
barriers, and exclusive calls get the world to themselves. The scheduler preserves the
model's ordering at every barrier, so it's observationally equivalent to sequential.

### The subtle part: shared calls that might write

Look at `sharedEffects` and `earlierEffectsSettled`. They handle a gap in the simple model:
what if a *shared* tool can write? Two shared calls run together by design, but if the first
writes a file the second reads, we're back to hazard 1.

omp's answer uses the tool's **approval tier**, its permission classification (Module 6). If a
shared call's tier isn't `"read"`, it's added to `sharedEffects`. Later shared calls receive
`earlierEffectsSettled`: a promise that resolves when those possibly-writing calls finish. They
still *start* concurrently, but the tool can choose to wait on that promise before doing the
part that depends on earlier effects. The original comment says it plainly: these calls "may
change files that a later call running beside them reads."

The permission system and the scheduler share one piece of metadata (does this tool only
read?). That's good design: **one fact, declared once, used for several decisions.**

### Results in call order

Even though tasks finish out of order, omp emits result messages strictly in call order:

```ts
// omp — agent-loop.ts, executeToolCalls
// Index of the first record whose result message has not been emitted yet.
let nextResultIndex = 0;
const flushResultMessages = (): void => {
	for (; nextResultIndex < records.length; nextResultIndex++) {
		const message = records[nextResultIndex].toolResultMessage;
		if (!message) return;
		emittedToolResults.push(message);
		stream.push({ type: "message_start", message });
		stream.push({ type: "message_end", message });
	}
};
```

Each time a tool finishes, this flush walks forward from the first un-emitted result and stops
at the first one that isn't ready. If call 2 finishes before call 1, call 2 waits in its record
until call 1 is done, then both are emitted, in order. It's like a printer queue that only
prints page 2 after page 1.

---

## Part 3: hermes. Plan the batch by path

Hermes takes a different approach: instead of each tool declaring a mode, a **planner** looks at
the whole batch and splits it into ordered **segments**, each either `"parallel"` or
`"sequential"`.

The entry point:

```python
# hermes — run_agent.py, _execute_tool_calls (trimmed)
def _execute_tool_calls(self, assistant_message, messages: list, effective_task_id: str, api_call_count: int = 0) -> None:
    """Execute the assistant's tool calls and append results to ``messages``.

    The segment planner splits the batch into runs of parallel-safe calls (read-only, non-overlapping file
    targets, opted-in MCP) separated by sequential barriers, run in emission order.
    """
    tool_calls = assistant_message.tool_calls
    # ...
    if len(tool_calls) <= 1:
        self._execute_tool_calls_sequential(*args)
    else:
        segments = _plan_tool_batch_segments(tool_calls, execution_cwd=exec_cwd)
        if len(segments) == 1:
            run = self._execute_tool_calls_concurrent if segments[0][0] == "parallel" else self._execute_tool_calls_sequential
            run(*args)
        else:
            execute_tool_calls_segmented(self, *args, segments=segments)
```

### Classifying tools

The planner starts from explicit lists:

```python
# hermes — agent/tool_dispatch_helpers.py
# Interactive / user-facing tools never run concurrently: any of these in a batch is a barrier.
_NEVER_PARALLEL_TOOLS = frozenset({"clarify", "manage_connections", "manage_catalog", "setup_beat", "set_theme"})

# Read-only tools with no shared mutable session state.
_PARALLEL_SAFE_TOOLS = frozenset({
    "connectors__execute",  # pure remote batches have per-dispatch idempotency keys
    "image_generate",
    "read_file",
    "search_files",
    "session_search",
    "skill_view",
    "skills_list",
    "vision_analyze",
    "web_extract",
    "web_search",
})

# Filesystem tools admitted by path overlap: readers may share a subtree, a writer conflicts
# with ANY overlapping reservation (so a batched read never observes pre-mutation state).
_PATH_SCOPED_READERS = frozenset({"read_file", "search_files"})
_PATH_SCOPED_WRITERS = frozenset({"write_file", "patch"})
```

Note what's **not** on the safe list: `terminal` (the shell). Shell commands are opaque
(hazard 3), so they're always a sequential barrier. This is an **allowlist**: anything not
explicitly declared safe is treated as unsafe. New tools are sequential by default until
someone thinks about them. That's the fail-safe default again.

### Classifying one call

```python
# hermes — agent/tool_dispatch_helpers.py (trimmed)
def _batch_admission(tool_call, execution_cwd: Optional[Path]) -> tuple[str, list[Path], bool] | None:
    """Classify one call for the planner: ``None`` = sequential barrier, else
    ``(effective_name, scoped_paths, is_writer)`` (empty paths = unscoped parallel-safe)."""
    tool_name = tool_call.function.name
    if tool_name in _NEVER_PARALLEL_TOOLS:
        return None
    try:
        function_args = json.loads(tool_call.function.arguments)
    except Exception:
        # ... log it ...
        return None              # unparseable args → sequential barrier
    if not isinstance(function_args, dict):
        return None
    # ...
    if name in _PATH_SCOPED_TOOLS:
        scoped = _extract_parallel_scope_paths(name, args, execution_cwd=execution_cwd)
        return (name, scoped, name in _PATH_SCOPED_WRITERS) if scoped else None
    if name in _PARALLEL_SAFE_TOOLS or name in _PARALLEL_SAFE_BRIDGE_LOOKUPS or _is_mcp_tool_parallel_safe(name):
        return name, [], False
    return None
```

Every uncertain case returns `None`, meaning "barrier": interactive tool, bad JSON, unknown
tool, a path-scoped tool whose path can't be determined. For file tools, it extracts the
**paths** each call touches and whether it writes.

### Building segments

```python
# hermes — agent/tool_dispatch_helpers.py (trimmed)
def _plan_tool_batch_segments(tool_calls, *, execution_cwd: Optional[Path] = None) -> list[tuple]:
    """Split a tool-call batch into ordered ``("parallel"|"sequential", calls)`` segments.

    Call order is preserved exactly (a later call never crosses an earlier barrier), so
    result order and side-effect boundaries match fully-sequential execution. Barriers:
    ``_NEVER_PARALLEL_TOOLS``, unparseable/non-dict args, anything not parallel-safe.
    Path-scoped tools join a run only if they don't conflict with its reservations:
    reader↔reader overlap stays parallel; any overlap involving a writer closes the run so
    the call starts a NEW run after the conflicting one lands. Runs shorter than two calls
    demote to sequential (it owns the richer inline dispatch); adjacent sequential merge.
    """
    segments: list[tuple] = []
    current: list = []
    reserved_paths: list[tuple[Path, bool]] = []  # (canonical_path, is_writer) for the current run

    for tool_call in tool_calls:
        admission = _batch_admission(tool_call, execution_cwd)
        if admission is None:
            _close_parallel()
            _extend_sequential([tool_call])
            continue
        _name, scoped_paths, is_writer = admission
        if any(
            (is_writer or existing_is_writer) and _paths_overlap(scoped_path, existing)
            for scoped_path in scoped_paths
            for existing, existing_is_writer in reserved_paths
        ):
            _close_parallel()
        reserved_paths.extend((p, is_writer) for p in scoped_paths)
        current.append(tool_call)

    _close_parallel()
    return segments
```

The key line is the overlap check: a conflict exists if the paths **overlap** and **at least
one side writes**. Two readers of the same file are fine. A reader and a writer of overlapping
paths are not. "Overlap" includes directories: `search_files("src/")` overlaps
`write_file("src/auth.ts")`.

Let's trace a batch:

```
1. read_file("src/a.ts")       reader, reserves src/a.ts
2. read_file("src/b.ts")       reader, no conflict          → joins run
3. search_files("src/")        reader, overlaps but reader↔reader → joins run
4. patch("src/a.ts")           WRITER, overlaps src/a.ts and src/ → close run, start a new one
5. read_file("README.md")      reader, no conflict with #4  → joins #4's run
6. terminal("npm test")        not parallel-safe            → barrier
```

Resulting segments:

```
[ parallel:   1, 2, 3 ]
[ parallel:   4, 5    ]
[ sequential: 6       ]
```

Calls 1–3 run together; when they're all done, 4 and 5 run together; then 6 runs alone. Order
across segments is exactly the model's order. Note also: *"Runs shorter than two calls demote to
sequential"*. A "parallel" segment of one call is pointless, so it's merged into the sequential
path.

### Comparing omp and hermes

| | omp | hermes |
|---|---|---|
| Who decides | Each tool declares `shared`/`exclusive` (optionally per-call) | A central planner, using allowlists and path analysis |
| Default for unknown tools | `shared` (concurrent) unless declared otherwise | Sequential barrier unless on an allowlist |
| File conflict detection | Coarse: possibly-writing shared calls expose `earlierEffectsSettled` for later calls to wait on | Fine: actual path overlap, reader/writer aware |
| Shell commands | Up to the tool's declaration | Always a barrier |
| Extending to new tools | Add a field on the tool | Add to a list (or MCP opt-in) |

Neither is strictly better. omp's design keeps knowledge **with the tool** (good for a big,
extensible tool set: a new tool brings its own rules). Hermes's design keeps knowledge **in one
place** with conservative defaults (easy to audit: one file tells you everything that can run
concurrently).

---

## Part 4: opencode. Start each call as it streams in

opencode takes a third approach, which you met in chapter 1.4: it starts each tool call **as
soon as that call finishes streaming**, before the model has even finished its response.

```ts
// opencode — packages/core/src/session/runner/step.ts (trimmed)
Stream.runForEach((event) =>
  Effect.gen(function* () {
    yield* publisher.publish(event)
    if (event.type !== "tool-call" || event.providerExecuted) return
    const cancel = makeCancel()
    toolRuns.push({
      call: event,
      cancel,
      fiber: yield* /* executeTool(event, cancel) → truncate output → publish result */
        .pipe(Effect.forkScoped),
    })
  }),
)
// ... later, after the stream ends:
const joined = yield* restore(Fiber.awaitAll(fibers)).pipe(Effect.exit)
```

In the step code, each local tool call becomes a background fiber the moment it arrives, and
the step waits for all of them at the end. The step itself doesn't impose an ordering between
calls. Coordination happens inside the tools and the services they use: for example, a tool
that needs the user's permission blocks on the permission service (chapter 6.2), and a user's
decline comes back through the fiber's typed error channel (`Permission.DeclinedError`).

What this buys is **latency**: there's no waiting for the end of the response before work
starts. The trade-off is that the strong sequential-equivalence guarantees of the other two
designs aren't enforced at this level. That's a deliberate engineering choice, and a good one
to think about when you design your own: **how much of the ordering burden do you put on the
scheduler, and how much on the tools?**

---

## Part 5: omp's speculative execution (briefly)

omp goes one step further than opencode on latency. A tool can declare a **speculation
policy**:

```ts
// omp — packages/agent/src/types.ts (comment on AgentTool.speculation)
/**
 * Declares the bounded, validated effect of a finalized call that may execute
 * before ordinary dispatch commits its result.
 */
speculation?: ToolSpeculationPolicy;
```

In short, a tool whose effects are bounded and known in advance may start executing while the
response is still streaming. Its result is "claimed" when normal dispatch reaches it, or
**discarded** if the turn turns out not to be runnable. You saw a hint of this in the loop
code: `SpeculativeOperationCoordinator.discardForMessage(message, "final message was not runnable")`.
It's like a CPU's speculative execution: do work early on a guess, throw it away if the guess
was wrong, and only allow it for work that's safe to throw away.

You don't need this in a first harness. It's included to show where the latency/correctness
trade-off leads when pushed hard.

---

## Part 6: A teaching implementation

Here's a simplified, hermes-style planner and executor for our Python loop. It's our own code,
and it's conservative on purpose:

```python
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path

READ_ONLY = {"read_file", "grep", "glob", "web_fetch"}
WRITERS   = {"write_file", "edit"}
# everything else (bash, ask_user, unknown tools) is a barrier

def touched_path(block):
    p = block.input.get("path")
    return Path(p).resolve() if p else None

def overlaps(a: Path, b: Path) -> bool:
    return a == b or a in b.parents or b in a.parents

def plan(calls):
    """Split calls into ordered segments: ('parallel', [...]) or ('sequential', [...])."""
    segments, current, reserved = [], [], []   # reserved: list of (path, is_writer)

    def close():
        nonlocal current, reserved
        if len(current) >= 2:
            segments.append(("parallel", current))
        elif current:
            segments.append(("sequential", current))
        current, reserved = [], []

    for c in calls:
        if c.name not in READ_ONLY | WRITERS:
            close(); segments.append(("sequential", [c])); continue
        path, writer = touched_path(c), c.name in WRITERS
        if writer and path is None:
            close(); segments.append(("sequential", [c])); continue
        if path and any((writer or w) and overlaps(path, p) for p, w in reserved):
            close()
        if path:
            reserved.append((path, writer))
        current.append(c)
    close()
    return segments

def run_batch(calls, dispatch, max_workers=8):
    results = {}
    for kind, group in plan(calls):
        if kind == "parallel":
            with ThreadPoolExecutor(max_workers=max_workers) as pool:
                for c, r in zip(group, pool.map(dispatch, group)):
                    results[c.id] = r
        else:
            for c in group:
                results[c.id] = dispatch(c)
    return [results[c.id] for c in calls]        # always in the model's original order
```

The last line is the result-ordering rule (hazard 5). And because `dispatch` never raises
(chapter 2.1), one failing call can't take down its whole segment.

---

## Key takeaways

1. Parallel tool execution is a big latency win, but it's only correct when it's
   **observationally equivalent to running the calls in order.**
2. The hazards: **read-after-write, lost updates, opaque shell commands, interactive tools,
   and result ordering.**
3. **omp**: tools declare `shared`/`exclusive` (optionally per call); a promise-chaining
   scheduler builds reader/writer barriers; uncertain → exclusive; results flushed in call order.
4. **hermes**: a central planner with allowlists and **path-overlap analysis** splits the batch
   into ordered parallel/sequential segments; anything uncertain is a barrier; shell is always
   a barrier.
5. **opencode**: starts each call as soon as it streams in, for minimum latency, and leaves
   coordination to tools and services.
6. Whatever the design: **fail safe** (unknown → sequential), and **emit results in the model's
   order.**

---

## Check your understanding

1. In omp's scheduler, a batch is `exclusive X`, `shared Y`, `shared Z`, `exclusive W`. Which
   calls can overlap in time?
2. Why does hermes treat a call with unparseable JSON arguments as a sequential barrier rather
   than just skipping the parallel check?
3. Using hermes's rules, can `search_files("src/")` and `read_file("src/a.ts")` run in parallel?
   What about `search_files("src/")` and `patch("src/a.ts")`?
4. omp's `resolveToolConcurrency` returns `"exclusive"` when the resolver throws. Why is that
   the right default?

<details>
<summary>Answers</summary>

1. Only Y and Z overlap with each other. X runs alone first; Y and Z start after X; W waits for
   Y and Z.
2. Because the planner can't know what the call touches (it can't extract a path), and the call
   will likely error anyway. The safe assumption for "unknown" is "might conflict", so it runs
   alone.
3. Yes: both are readers, and reader-reader overlap is fine. No: the paths overlap and `patch`
   is a writer, so the run closes and `patch` starts a new segment after the search finishes.
4. Exclusive is the ordering that can never race. If you can't determine whether a call is safe
   to share, assuming it isn't costs a little speed; assuming it is could corrupt files.

</details>

---

**Next:** [2.5 — Three loops compared](./05-three-loops-compared.md). omp, opencode, and hermes
side by side: same idea, different engineering.
