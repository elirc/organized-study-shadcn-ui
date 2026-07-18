# JS/TS/Node Deep-Dive Question Cards

Fourteen cards. Every one is anchored to a place this repo exercises the concept, so your answers carry evidence instead of trivia. Format follows the Interview Question Card template; practice each aloud in ≤90 seconds.

---

## Q1: What happens when you `Promise.all` over a map of async calls — and how do you avoid duplicate work?

Round: JS/TS deep-dive
What it's really testing: event-loop model, in-flight deduplication.
Repo anchor: [`fetcher.ts#L40-L51, L121-L124`](../../../packages/shadcn/src/registry/fetcher.ts#L40-L51) — the promise is cached *before* it resolves.
Junior answer sounds like: "Promise.all runs them in parallel."
Mid-level answer adds: they run *concurrently* on one thread; caching the promise (not the value) means a second request for the same URL awaits the same in-flight fetch — no lock needed because JS is single-threaded between awaits.
Senior answer includes: the failure mode — a rejected promise stays cached, poisoning that key; and the eviction/TTL question for long-lived processes (this repo's MCP server).
Likely follow-ups: "What's the difference from `Promise.allSettled`?" "How would you add a concurrency limit?" (point at [build-registry.mts:69-76](../../../apps/v4/scripts/build-registry.mts#L69-L76) deriving limits from `availableParallelism()`).
Practice drill: whiteboard the timeline of two concurrent `fetchRegistry(["a.json"])` calls.

## Q2: Serial vs parallel awaits — when does order matter?

Round: JS/TS deep-dive
What it's really testing: whether you see data dependencies.
Repo anchor: [`update-files.ts#L81-L86`](../../../packages/shadcn/src/utils/updaters/update-files.ts#L81-L86) — `Promise.all([getProjectInfo, getRegistryBaseColor])` (independent, parallel) vs the updater sequence in [add-components.ts:116-155](../../../packages/shadcn/src/utils/add-components.ts#L116-L155) (dependent, deliberately serial, CSS last).
Junior: "always Promise.all, it's faster."
Mid: parallelize only independent work; the updater chain is serial *because ordering is a contract* (deps before files, CSS last to trigger one watcher rebuild).
Senior: frames it as side-effect ordering vs pure reads; mentions that making the serial chain parallel is a *correctness* bug that tests may not catch (watcher behavior isn't asserted).
Follow-ups: "How would you find accidental serial awaits?" (lint rule, tracing).
Drill: find one more `Promise.all` in the repo and classify it ([lib/registry.ts:157-168](../../../apps/v4/lib/registry.ts#L157-L168) — parallel file reads).

## Q3: How does zod give you both runtime safety and static types?

Round: JS/TS deep-dive
What it's really testing: `z.infer`, parse-don't-validate, boundary thinking.
Repo anchor: [`schema.ts#L179-L193`](../../../packages/shadcn/src/registry/schema.ts#L179-L193) — `registryItemSchema` + `export type RegistryItem = z.infer<typeof registryItemSchema>`.
Junior: "zod checks types at runtime."
Mid: one declaration produces validator + type; `parse()` at trust boundaries (network: [resolver.ts:82-84](../../../packages/shadcn/src/registry/resolver.ts#L82-L84); disk: [fetcher.ts:147](../../../packages/shadcn/src/registry/fetcher.ts#L147)) converts `unknown` into typed data or a structured error.
Senior: cost model — parsing every payload has CPU cost and schema-evolution risk (strict vs passthrough: see `.passthrough()` at [resolver.ts:112-120](../../../packages/shadcn/src/registry/resolver.ts#L112-L120) chosen so unknown fields survive a round-trip); and the duplicated JSON Schema noted at [schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4) as drift risk.
Follow-ups: "safeParse vs parse?" (see [build.ts:44-53](../../../packages/shadcn/src/commands/build.ts#L44-L53) using safeParse to *skip* bad items).
Drill: explain aloud why `addOptionsSchema.parse` at [add.ts:65-69](../../../packages/shadcn/src/commands/add.ts#L65-L69) runs before anything else.

## Q4: Explain discriminated unions and when you'd reach for them.

Round: JS/TS deep-dive
What it's really testing: modeling invalid-states-unrepresentable.
Repo anchor: [`schema.ts#L100-L114`](../../../packages/shadcn/src/registry/schema.ts#L100-L114) — `target` is required *only* for `registry:file`/`registry:page`.
Junior: defines the syntax.
Mid: gives this repo's example: requiredness varying by tag, enforced by schema rather than scattered ifs; narrowing via the `type` field.
Senior: contrasts with class hierarchies and with validating in code; notes exhaustiveness checking (`never` trick) as the maintenance guard when the union grows.
Follow-ups: "How does zod's discriminatedUnion differ from a plain union?" (O(1) dispatch on the tag; better errors).
Drill: sketch the narrowing `if (file.type === "registry:page")` gives you.

## Q5: What do `export`/`bin`/conditional exports in package.json actually do?

Round: JS/TS deep-dive (Node)
What it's really testing: module-system literacy — the thing juniors copy-paste and seniors debug.
Repo anchor: [`packages/shadcn/package.json#L30-L63`](../../../packages/shadcn/package.json#L30-L63) — eight subpath exports (`shadcn/registry`, `shadcn/schema`, `shadcn/mcp`, …) plus `bin`.
Junior: "it says where the main file is."
Mid: exports map defines the *public surface* — deep imports like `shadcn/dist/foo` are blocked; `bin` makes `npx shadcn` run `dist/index.js`; `types` per subpath keeps TS resolution working.
Senior: exports-as-contract: the site imports `shadcn/schema` ([blocks.ts:3](../../../apps/v4/lib/blocks.ts#L3)), so the CLI package is *also* a library, and its export map is a semver commitment; also names dual-consumer risk (CLI process vs bundled site) and why `"type": "module"` matters here.
Follow-ups: "What breaks if you rename `./schema`?" (every external registry tooling).
Drill: list which exports exist and who consumes each.

## Q6: How do you safely modify source code programmatically?

Round: JS/TS deep-dive
What it's really testing: AST vs string manipulation judgment.
Repo anchor: [`transformers/index.ts#L43-L72`](../../../packages/shadcn/src/utils/transformers/index.ts#L43-L72) (ts-morph pipeline) **contrasted with** [`apps/v4/lib/registry.ts#L252-L286`](../../../apps/v4/lib/registry.ts#L252-L286) (regex `fixImport`).
Junior: "use replace()."
Mid: AST for arbitrary user-bound output (parse → mutate nodes → print), regex acceptable for a closed, self-owned corpus where failure is cosmetic; this repo deliberately uses both.
Senior: blast-radius framing (CLI writes into strangers' projects; site rewrites its own display copies) and the cost axis (parser dependency, performance, maintainability of 20 regexes vs 20 visitors).
Follow-ups: "Show a string regex would corrupt." (`"export default"` inside a string literal — [registry.ts:196](../../../apps/v4/lib/registry.ts#L196) `replaceAll` has exactly this exposure.)
Drill: 90-second aloud answer using the two anchors as the spine.

## Q7: How does Node resolve `@/src/...` imports in this repo — and what happens after build?

Round: JS/TS deep-dive
What it's really testing: path aliases are a *compile-time* fiction.
Repo anchor: [`packages/shadcn/tsconfig.json`](../../../packages/shadcn/tsconfig.json) paths + tsup bundling ([tsup.config.ts](../../../packages/shadcn/tsup.config.ts)); the CLI *itself* resolves users' aliases with `tsconfig-paths` ([update-files.ts:38, 87](../../../packages/shadcn/src/utils/updaters/update-files.ts#L87) `loadConfig`).
Junior: "@ is a shortcut for src."
Mid: aliases exist only for the TS compiler/bundler; at runtime the bundle has them resolved away; and this repo is *meta* about it — it reads the target project's tsconfig to rewrite `@/` imports in emitted components (transformImport).
Senior: edge cases — multiple paths per alias, `baseUrl` interplay, monorepo hoisting; why the CLI locates the right alias by *reading* tsconfig rather than guessing ([resolve-import.ts](../../../packages/shadcn/src/utils/resolve-import.ts)).
Drill: trace how `@/lib/utils` in registry source becomes `~/lib/utils` in a project whose alias is `~`.

## Q8: Where does process state live in a CLI, and what's risky about module-level mutable state?

Round: JS/TS deep-dive (Node)
What it's really testing: lifecycle reasoning.
Repo anchor: [`context.ts#L1-L24`](../../../packages/shadcn/src/registry/context.ts#L1-L24) — a module-level headers map, set during resolution, cleared in `finally` ([add.ts:313-315](../../../packages/shadcn/src/commands/add.ts#L313-L315)).
Junior: doesn't see the state at all.
Mid: it's a pragmatic singleton — fine for a one-command process; the `finally { clearRegistryContext() }` is the cleanup contract.
Senior: the same module is loaded by the long-lived MCP server, where two concurrent tool calls could interleave `setRegistryHeaders` — an **isolation** hazard introduced by a *consumer* change, not a code change. Proposes AsyncLocalStorage or passing context explicitly.
Follow-ups: "How would you detect this in review?" (grep for top-level `let`/mutable module scope in shared packages).
Drill: describe the interleaving that leaks headers between two registries.

## Q9: Explain `process.exit`, signal handling, and why sprinkling exits is a design smell.

Round: JS/TS deep-dive (Node)
What it's really testing: process model, cleanup discipline.
Repo anchor: [`index.ts#L19-L20`](../../../packages/shadcn/src/index.ts#L19-L20) (SIGINT/SIGTERM → exit 0) and the many `process.exit(1)` calls in [add.ts](../../../packages/shadcn/src/commands/add.ts#L128-L132) (e.g. 128-132, 151-153).
Junior: "process.exit stops the program."
Mid: exit skips pending async work and `finally` blocks in flight; exit codes are the CLI's API to shells/CI (tests assert them: [add.test.ts expectCommandSuccess](../../../packages/tests/src/tests/add.test.ts#L17-L27)).
Senior: notes the tension with partial-install atomicity (Step 4 of [system design](04-system-design-from-this-repo.md)); prefers throwing typed errors up to one exit point (`handleError`) over scattered exits, and can say why this codebase gets away with it (short-lived, idempotent-ish updaters).
Drill: find one `process.exit` that could strand a spinner or backup file.

## Q10: How do you read env config safely, and what's the failure mode of defaulting?

Round: JS/TS deep-dive (Node)
What it's really testing: 12-factor habits, silent-failure sensitivity.
Repo anchor: [`constants.ts#L4-L5`](../../../packages/shadcn/src/registry/constants.ts#L4-L5) (`REGISTRY_URL ?? prod`) and [`env.ts#L1-L3`](../../../packages/shadcn/src/registry/env.ts#L1-L3) (missing var → `""`).
Junior: "process.env.X with a default."
Mid: the `REGISTRY_URL` default is a *good* silent default (prod behavior); the `""` expansion is a *bad* silent default (drops auth headers → mystery 401) — same mechanism, opposite verdicts, because one fails loud downstream and the other fails quiet.
Senior: proposes validation at startup for required vars, names the helper already present (`extractEnvVars`, [env.ts:5-15](../../../packages/shadcn/src/registry/env.ts#L5-L15)) that could power a warning, and connects to the test seam (tests override `REGISTRY_URL` — [helpers.ts:82-89](../../../packages/tests/src/utils/helpers.ts#L82-L89)).
Drill: classify three env reads in any codebase you know as loud-fail or quiet-fail.

## Q11: What is Kahn's algorithm and when did you last need a topological sort?

Round: JS/TS deep-dive (algorithms in production)
What it's really testing: whether your algorithms knowledge connects to real systems.
Repo anchor: [`resolver.ts#L697-L743`](../../../packages/shadcn/src/registry/resolver.ts#L697-L743) — in-degree map, zero-degree queue, cycle fallback.
Junior: recites DFS post-order or blanks.
Mid: explains in-degree/queue in plain words and gives the production context: install order for component dependencies.
Senior: discusses the cycle *policy* (append leftovers, don't fail — [722-740](../../../packages/shadcn/src/registry/resolver.ts#L722-L740)), identity hashing for multi-source nodes ([578-590](../../../packages/shadcn/src/registry/resolver.ts#L578-L590)), and stability requirements interacting with the theme-first re-sort ([294-302](../../../packages/shadcn/src/registry/resolver.ts#L294-L302)).
Drill: hand-run it on 4 nodes with one cycle.

## Q12: How do you build a CLI that's testable end-to-end?

Round: JS/TS deep-dive / testing hybrid
What it's really testing: seams and process spawning.
Repo anchor: [`helpers.ts#L30-L96`](../../../packages/tests/src/utils/helpers.ts#L30-L96) — execa spawns the *built* binary with env-injected registry URL; `reject: false`; explicit exit-code asserts.
Junior: "mock everything and unit test."
Mid: two seams make it testable: `REGISTRY_URL` (swap backend) and `cwd` (fixture dirs, unique per test for parallel **isolation**, [18-28](../../../packages/tests/src/utils/helpers.ts#L18-L28)); testing the built artifact catches bundling bugs unit tests can't.
Senior: cost accounting — this suite needs a server and a build (slow), so graph logic gets 2,400 lines of *unit* tests instead ([resolver.test.ts](../../../packages/shadcn/src/registry/resolver.test.ts)); test money goes where each failure class actually lives.
Drill: name which bug class each layer would catch for Flow 1.

## Q13: `unknown` vs `any` — show me a real consequence.

Round: JS/TS deep-dive
What it's really testing: type-safety discipline beyond definitions.
Repo anchor: the fetch layer returns parsed-`unknown`-into-schema ([fetcher.ts:118](../../../packages/shadcn/src/registry/fetcher.ts#L118) → `response.json()` flowing into `registryItemSchema.parse` at call sites); counter-example: `registryCache = new Map<string, Promise<any>>` ([fetcher.ts:24](../../../packages/shadcn/src/registry/fetcher.ts#L24)) and the eslint-disabled `any` at [lib/registry.ts:15-16](../../../apps/v4/lib/registry.ts#L15-L16).
Junior: "any disables checking, unknown is safer."
Mid: `unknown` forces narrowing before use — with zod, narrowing *is* parsing; the `any` in the cache is contained because every consumer re-parses.
Senior: "containment" as the review criterion: an `any` is acceptable when all exits from it pass through a validator; unacceptable when it leaks into signatures. Points at the deliberate `.passthrough()` ([resolver.ts:120](../../../packages/shadcn/src/registry/resolver.ts#L120)) as typed looseness done on purpose.
Drill: find one more `any` and judge: contained or leaking?

## Q14: How does `deepmerge` behave, and when is merge order a correctness issue?

Round: JS/TS deep-dive
What it's really testing: data-flow reasoning about last-write-wins.
Repo anchor: [`resolver.ts#L304-L330`](../../../packages/shadcn/src/registry/resolver.ts#L304-L330) — cssVars/css/envVars merged across items *in topologically sorted order*; [config.ts:20-37](../../../packages/shadcn/src/registry/config.ts#L20-L37) merging defaults under user config.
Junior: "deepmerge combines objects."
Mid: later sources win on conflicts, so the sort above the merge is an invisible precondition — themes first means components can override theme tokens, not vice versa.
Senior: calls this an **implicit invariant** (nothing enforces sort-before-merge except code order), proposes a regression test that breaks if someone reorders, and mentions array-merge semantics as the classic deepmerge footgun (`deepmerge.all` on dependency arrays at [347-350](../../../packages/shadcn/src/registry/resolver.ts#L347-L350) — what happens to duplicates?).
Drill: two items set `cssVars.light.primary`. Which wins? Walk the code path that decides.
