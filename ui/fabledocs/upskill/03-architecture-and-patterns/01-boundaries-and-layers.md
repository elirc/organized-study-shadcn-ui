# Boundaries and Layers

A **boundary** is a line where one side can change without the other noticing, enforced by a **contract** (types, schema, or protocol). A **layer** is a set of modules sharing an altitude: same kinds of inputs, same kinds of decisions. Judging a codebase = asking, for each layer, "what does it own, and what leaks?"

## The CLI's layer cake

```
argv/prompts        commands/*            ← UX + orchestration ONLY
   │ contract: option schemas (zod)
resolution          registry/*            ← WHAT to install (network, graph, auth)
   │ contract: registryResolvedItemsTreeSchema (resolver.ts:346-357)
application         utils/updaters/*      ← HOW changes land (disk writes, prompts for overwrite)
   │ contract: per-updater args + Config
adaptation          utils/transformers/*  ← per-file source rewriting (near-pure)
support             utils/* (config, project-info, logging, errors)
```

### What each layer owns / must not own

- **commands** own flags, confirmation prompts, exit codes, sequencing. Must not own: business rules. Test: could you write an alternate frontend (the MCP server *is* one) without duplicating logic? Mostly yes — the MCP server reuses `searchRegistries`/`getRegistryItems` directly ([mcp/index.ts:1](../../../packages/shadcn/src/mcp/index.ts#L1)).
- **registry** owns fetching, caching, auth headers, dependency resolution, schema validation. Must not own: file placement. It doesn't — files pass through as data; targets are resolved later ([update-files.ts:113-120](../../../packages/shadcn/src/utils/updaters/update-files.ts#L113-L120)).
- **updaters** own idempotent application of one concern each. Must not own: network. They don't fetch — with one exception, noted below.
- **transformers** own AST-level adaptation. Near-pure: `SourceFile` in, text out ([transformers/index.ts:43-72](../../../packages/shadcn/src/utils/transformers/index.ts#L43-L72)); the temp-file creation ([L38-L41](../../../packages/shadcn/src/utils/transformers/index.ts#L38-L41)) is incidental I/O worth noticing but not architectural.

## Boundary wins worth citing

1. **The resolved-tree contract.** Everything above disk-writing communicates through one schema-validated value ([resolver.ts:346-357](../../../packages/shadcn/src/registry/resolver.ts#L346-L357)). You can unit-test resolution with zero filesystem, and application with zero network — which is exactly how the test suite is shaped (resolver.test.ts vs packages/tests).
2. **`REGISTRY_URL` as a swappable backend** ([constants.ts:4-5](../../../packages/shadcn/src/registry/constants.ts#L4-L5)) — the entire production backend replaced by one env var; dev, tests, and self-hosters all ride the same seam.
3. **Exports map as intra-repo API** — the site consumes `shadcn/schema` and `shadcn/utils` only through published subpaths ([apps/v4/scripts/build-registry.mts:10-16](../../../apps/v4/scripts/build-registry.mts#L10-L16)), never `../../packages/shadcn/src/...`. The monorepo *could* deep-import; the discipline not to is what keeps the CLI publishable.
4. **Generated-artifact quarantine** — `__index__` and `public/r` are outputs; sources live in `registry/bases` and `examples`. The dunder naming makes the boundary visible in every diff.

## Boundary leaks (real, citable, discussable)

1. **updateFiles reaches back into the registry layer**: [update-files.ts:81-86](../../../packages/shadcn/src/utils/updaters/update-files.ts#L81-L86) calls `getRegistryBaseColor` (network!) from inside an updater. The layering says updaters don't fetch; this one does, because css-var transforms need base-color data. Fix directions: pass baseColor in via the resolved tree, or accept and document the exception. Great review-kata material.
2. **Hidden channel: registry context.** Headers flow fetcher-ward through module state ([context.ts](../../../packages/shadcn/src/registry/context.ts)), not through parameters — a boundary bypassed *within* the registry layer. Cost: invisible in signatures; risk under concurrency ([08/01 Q8](../08-interview-prep/01-js-ts-node-deep-dive.md#q8)).
3. **Command logic bleeding into utils**: `add-components.ts` owns prompt-adjacent decisions (`shouldOverwriteCssVars` fetches items *again* to decide a prompt default — [add-components.ts:431-445](../../../packages/shadcn/src/utils/add-components.ts#L431-L445)). Double-fetch across a boundary to answer a UX question — smell, mitigated by the fetch cache, worth an issue.
4. **The v0 special case** — `/chat/b/` pattern matching appears in *three* layers: command ([add.ts:256-258](../../../packages/shadcn/src/commands/add.ts#L256-L258)), orchestration ([add-components.ts:62-63](../../../packages/shadcn/src/utils/add-components.ts#L62-L63)), and URL resolution ([builder.ts:151-158](../../../packages/shadcn/src/registry/builder.ts#L151-L158)). A partner-specific string leaked across the cake. If v0 changes URL shape, three files change — that's the definition of a leak.

## The site's simpler cake

route (page.tsx) → lib (registry/blocks/source) → generated indexes → filesystem. One leak to know: components sometimes import registry UI from *specific* styles ([component-preview-tabs.tsx:15-23](../../../apps/v4/components/component-preview-tabs.tsx#L15-L23) pulls from three different style dirs in one file) — deliberate for demos, but it means site chrome is coupled to particular generated styles existing.

## Drill

Pick leak #4 (v0). Design the fix: one module owning "is this a v0 URL / how do we adapt," with the three call sites delegating. Write the function signature and where it lives. Self-grade — Basic: a shared `isV0Url()`. Solid: also owns the `/json` suffix rewrite and the app-index behavior flag. Strong: notes the migration order (add module → point three sites → tests per site → delete inline checks) and the blast radius if v0 URLs change mid-migration.

Interview angle: "Tell me about a well-layered codebase" and "tell me about a boundary violation you found" — you now have named, lined examples of both *in the same repo*, which is far more credible than a story where everything was perfect.
