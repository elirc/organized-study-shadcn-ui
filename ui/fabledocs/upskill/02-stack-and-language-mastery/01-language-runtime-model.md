# Language & Runtime Model

## The event loop, told through this repo

Mental model: one thread runs your JS; I/O is delegated to the platform; callbacks/continuations queue up (macrotasks) or jump the line (microtasks — resolved promises). `await` = "park this function, run other queued work, resume when the promise settles."

Where this repo uses it well:
- **Concurrent fan-out**: fetching N registry paths with `Promise.all` over `paths.map(async ...)` ([fetcher.ts:40-51](../../../packages/shadcn/src/registry/fetcher.ts#L40-L51)). Nothing is "parallel" — one thread interleaves N in-flight requests.
- **In-flight deduplication with zero locks**: the promise cache ([fetcher.ts:45-51](../../../packages/shadcn/src/registry/fetcher.ts#L45-L51)) works *because* JS is single-threaded between awaits: check-then-set on a Map cannot race. Say that sentence in an interview and you've demonstrated event-loop understanding better than any setTimeout quiz.
- **Deliberate serialization**: updaters run one-by-one ([add-components.ts:116-155](../../../packages/shadcn/src/utils/add-components.ts#L116-L155)) because they're order-dependent side effects.
- **Bounded parallelism**: the build script caps concurrency from `availableParallelism()` ([build-registry.mts:69-76](../../../apps/v4/scripts/build-registry.mts#L69-L76)) — the missing piece juniors forget when they discover `Promise.all` (10,000 concurrent file handles is a crash, not a speedup).

Sharp edges here:
- A rejected promise inside `Promise.all` rejects the whole batch — one bad registry URL fails the fetch of all ([fetcher.ts:40-128](../../../packages/shadcn/src/registry/fetcher.ts#L40-L128)); contrast with per-item try/catch in the recursive resolver ([resolver.ts:444-467](../../../packages/shadcn/src/registry/resolver.ts#L444-L467)) which degrades gracefully instead. Two policies, both defensible, chosen per context.
- Module-level state + async = **interleaving risk** when the process is long-lived ([context.ts:5-14](../../../packages/shadcn/src/registry/context.ts#L5-L14) under the MCP server) — see Q8 in [08/01](../08-interview-prep/01-js-ts-node-deep-dive.md).

Pitfall checklist: ☐ `forEach(async ...)` doesn't await (grep this repo — the `payload.forEach` merges at [resolver.ts:304-329](../../../packages/shadcn/src/registry/resolver.ts#L304-L329) are safe because the callbacks are sync; can you articulate why that matters?) ☐ `await` in a loop = serial (sometimes wanted!) ☐ unhandled rejection kills Node ≥15.

## The process model (Node specifics)

- Entry, signals, exit codes: [index.ts:19-20](../../../packages/shadcn/src/index.ts#L19-L20) maps SIGINT/SIGTERM to clean exit; commands use exit codes as their API contract (asserted by tests: [add.test.ts:17-27](../../../packages/tests/src/tests/add.test.ts#L17-L27)).
- Child processes: tests spawn the CLI via execa ([helpers.ts:40-51](../../../packages/tests/src/utils/helpers.ts#L40-L51)); the build script spawns CLI builds too ([build-registry.mts:1](../../../apps/v4/scripts/build-registry.mts#L1) imports `spawn`).
- Env as input: `REGISTRY_URL` consumed at module load ([constants.ts:4-5](../../../packages/shadcn/src/registry/constants.ts#L4-L5)) — note the subtlety: *module-load-time* env reads mean setting the var after import does nothing. That's a real debugging trap.

## ESM throughout

`"type": "module"` in every package ([package.json:6](../../../package.json#L6), [packages/shadcn/package.json:29](../../../packages/shadcn/package.json#L29)). Consequences you should be able to explain: `import`-only syntax, `fileURLToPath(import.meta.url)` replacing `__dirname` ([helpers.ts:9](../../../packages/tests/src/utils/helpers.ts#L9), [build-registry.mts:7](../../../apps/v4/scripts/build-registry.mts#L7)), and subpath exports gating the public surface ([packages/shadcn/package.json:30-62](../../../packages/shadcn/package.json#L30-L62)).

## Drills

1. Predict: two `getRegistryItems(["button"])` calls issued concurrently under the MCP server — how many HTTP requests? Trace [api.ts:94-106](../../../packages/shadcn/src/registry/api.ts#L94-L106) (note `useCache = false` default and `clearRegistryContext()`!) and revise your answer. Self-grade — Strong: you caught that `getRegistryItems` defaults the cache OFF, unlike `resolveRegistryTree` at [resolver.ts:129-132](../../../packages/shadcn/src/registry/resolver.ts#L129-L132) which defaults it ON.
2. Rewrite (on paper) [search.ts:22-37](../../../packages/shadcn/src/registry/search.ts#L22-L37)'s serial registry loop as bounded-concurrent. What ordering guarantee do you lose, and does the output depend on it?

## Interview angle

- "Explain the event loop" → answer with the promise-cache-as-lock-free-dedup story (Q1, [08/01](../08-interview-prep/01-js-ts-node-deep-dive.md#q1)).
- "Serial vs parallel awaits" → updater chain vs fetch fan-out (Q2).
- "How do CLIs communicate failure?" → exit codes as contract (Q9).
- "ESM vs CJS" → subpath exports + `import.meta.url` from this repo, not folklore.
