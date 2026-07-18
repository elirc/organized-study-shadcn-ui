# Key Flows

Eight end-to-end traces. Each is used elsewhere in the curriculum, but rotated — no single flow carries the course. "Persistence" in this repo means the filesystem (the user's project and the generated registry JSON); there is no database.

---

## Flow 1: `shadcn add button` — the core CLI flow

Why this flow matters: it's the product. Everything else (registry build, docs site, MCP) exists to feed or explain this flow.

Open these files first:
- [`packages/shadcn/src/commands/add.ts#L46-L69`](../../../packages/shadcn/src/commands/add.ts#L46-L69) — command definition and option parsing
- [`packages/shadcn/src/utils/add-components.ts#L34-L71`](../../../packages/shadcn/src/utils/add-components.ts#L34-L71) — orchestrator entry

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | CLI | [add.ts:63-69](../../../packages/shadcn/src/commands/add.ts#L63-L69) | zod parses argv into `addOptionsSchema` | `{components: string[], yes, overwrite, cwd, ...}` | Bad flags die here, not deep in the flow |
| 2 | CLI | [add.ts:71](../../../packages/shadcn/src/commands/add.ts#L71) | `loadEnvFiles(cwd)` loads user `.env` | env mutations | Secrets enter process env for registry auth |
| 3 | Config | [add.ts:75-94](../../../packages/shadcn/src/commands/add.ts#L75-L94) | `getConfig` reads `components.json`; unknown `@namespaces` get registered | `Config` | Missing config triggers init fallback (step 5) |
| 4 | Registry | [add.ts:98-135](../../../packages/shadcn/src/commands/add.ts#L98-L135) | Peek at first item's type; styles/themes require a confirm prompt (they overwrite CSS vars) | `registryItemSchema` | Destructive overwrite gated by prompt |
| 5 | Preflight | [add.ts:157-211](../../../packages/shadcn/src/commands/add.ts#L157-L211) | `preFlightAdd`; on `MISSING_CONFIG`, prompt + run full `init` | error record | Recovery path re-enters init with user's components appended |
| 6 | Resolver | [add-components.ts:92](../../../packages/shadcn/src/utils/add-components.ts#L92) | `resolveRegistryTree` fetches items + all `registryDependencies` recursively | merged tree (deps, files, cssVars, css, envVars, fonts, docs) | Network; partial failures |
| 7 | Security | [add-components.ts:100-104, 447-462](../../../packages/shadcn/src/utils/add-components.ts#L447-L462) | every `file.target` checked by `isSafeTarget` | `string` paths | Path traversal from hostile registry JSON — install aborts |
| 8 | Updaters | [add-components.ts:116-140](../../../packages/shadcn/src/utils/add-components.ts#L116-L140) | dependencies → tailwind config → env vars → fonts → files | per-updater | Order matters; each updater is its own merge policy |
| 9 | Transform | [transformers/index.ts:43-72](../../../packages/shadcn/src/utils/transformers/index.ts#L43-L72) | each file's source runs through ts-morph transformers (imports, RSC, css vars, prefix, RTL, icons, cleanup) | TSX source text | AST rewrite bugs corrupt user code |
| 10 | Persistence | [add-components.ts:144-155](../../../packages/shadcn/src/utils/add-components.ts#L144-L155) | CSS written **last** so file watchers rebuild once everything is in place | CSS text | Comment documents the invariant |

Validation and authorization: input validation at step 1 ([add.ts:33-44](../../../packages/shadcn/src/commands/add.ts#L33-L44)); every fetched payload re-validated with `registryItemSchema.parse` ([resolver.ts:80-104](../../../packages/shadcn/src/registry/resolver.ts#L80-L104)); target-path authorization at step 7. There is no user identity — "authorization" here is *the registry is untrusted, the user's disk is the protected resource*.

Persistence and side effects: package installs (via detected package manager), file writes, `.env` merge, CSS mutation. All under the user's cwd, gated by overwrite prompts in [update-files.ts](../../../packages/shadcn/src/utils/updaters/update-files.ts).

Tests that cover it: [`packages/tests/src/tests/add.test.ts#L29-L80`](../../../packages/tests/src/tests/add.test.ts#L29-L80) runs the real binary against a fixture Next app and asserts files exist.

What juniors usually miss: the ordering guarantees (deps before files, CSS last) are load-bearing, not stylistic.
What seniors notice: `handleError` + `process.exit` scattered through the flow means partial installs are possible — there's no rollback/transaction concept (init has file backups; add does not).

Interview angle: "Design a CLI that installs code into arbitrary user projects" — this flow is your worked answer: validate early, treat remote data as hostile, make writes idempotent, order side effects.

Drill: run `pnpm shadcn add dialog` against your local registry and, from the output alone, list which updaters actually did work. Then confirm in code.
Self-grade — Basic: names the files created. Solid: maps each output line to an updater. Strong: explains why CSS came last and what breaks if it didn't.

---

## Flow 2: Registry dependency resolution — the graph flow

Why this flow matters: `button` is trivial, but `login-01` pulls a block that depends on `button`, `card`, `input`, `label`, each possibly from different sources. Getting install order and deduplication right is the hardest pure-logic problem in the repo.

Open these files first:
- [`resolver.ts#L124-L364`](../../../packages/shadcn/src/registry/resolver.ts#L124-L364) — `resolveRegistryTree`
- [`resolver.ts#L622-L743`](../../../packages/shadcn/src/registry/resolver.ts#L622-L743) — Kahn's algorithm

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Resolver | [resolver.ts:138-147](../../../packages/shadcn/src/registry/resolver.ts#L138-L147) | dedupe requested names, fetch each | `Map<name, item>` | — |
| 2 | Resolver | [resolver.ts:149-186](../../../packages/shadcn/src/registry/resolver.ts#L149-L186) | tag each item with `_source`; recurse into `registryDependencies` | items + registry names | unconfigured `@namespace` throws `RegistryNotConfiguredError` ([162-169](../../../packages/shadcn/src/registry/resolver.ts#L162-L169)) |
| 3 | Recursion | [resolver.ts:366-473](../../../packages/shadcn/src/registry/resolver.ts#L366-L473) | `visited` set prevents infinite loops on cycles | `Set<string>` | fetch errors for plain names swallowed ([464-467](../../../packages/shadcn/src/registry/resolver.ts#L464-L467)) — silent degradation |
| 4 | Sort | [resolver.ts:289-302](../../../packages/shadcn/src/registry/resolver.ts#L289-L302) | topological sort (deps first), then stable-partition themes to front | sorted item list | cycle fallback appends leftovers ([722-740](../../../packages/shadcn/src/registry/resolver.ts#L722-L740)) instead of failing |
| 5 | Merge | [resolver.ts:304-330](../../../packages/shadcn/src/registry/resolver.ts#L304-L330) | `deepmerge` tailwind/cssVars/css/envVars across items **in sorted order** | merged objects | last-write-wins: merge order is a hidden contract |
| 6 | Dedupe | [resolver.ts:331-335](../../../packages/shadcn/src/registry/resolver.ts#L331-L335) | files deduplicated by resolved target path | file list | two sources targeting the same path: one wins |
| 7 | Contract | [resolver.ts:346-357](../../../packages/shadcn/src/registry/resolver.ts#L346-L357) | output re-validated against `registryResolvedItemsTreeSchema` | tree | schema is the module's exit contract |

Identity subtlety: items are keyed by `name` + SHA-256 of their source ([computeItemHash, resolver.ts:578-590](../../../packages/shadcn/src/registry/resolver.ts#L578-L590)) so two different registries can both ship a `button` without colliding. Ambiguous dependency matches just take the first ([674-687](../../../packages/shadcn/src/registry/resolver.ts#L674-L687)) — a documented-in-code shrug worth discussing.

Tests that cover it: [`resolver.test.ts`](../../../packages/shadcn/src/registry/resolver.test.ts) (2,403 lines — the repo's largest test file; the ratio to its 743-line subject tells you where the authors think the risk is).

What juniors usually miss: why sort at all — "just install in fetch order" breaks themes-before-components and deps-before-dependents.
What seniors notice: cycles don't fail the install (availability chosen over strictness), and the deepmerge order dependency is an invariant enforced only by the sort above it.

Interview angle: classic "you have tasks with dependencies, order them" — but you can answer with production texture: hashing for multi-source identity, cycle tolerance, why themes jump the queue.

Drill: on paper, resolve `["login-01"]` where login-01 → {button, card}, card → {button}. Write the fetch set, the graph, in-degrees, and final order.
Self-grade — Basic: correct order. Solid: dedupes button and explains visited-set. Strong: explains what happens if card and button both define `cssVars.light.primary`.

---

## Flow 3: Namespaced registries and auth — the security boundary

Why this flow matters: third parties host their own registries (`@acme/navbar`). Auth tokens must reach the right host and *only* that host, and secrets must never be committed in `components.json`.

Open these files first:
- [`builder.ts#L21-L96`](../../../packages/shadcn/src/registry/builder.ts#L21-L96) — URL + header construction
- [`env.ts#L1-L15`](../../../packages/shadcn/src/registry/env.ts#L1-L15) — `${VAR}` expansion
- [`context.ts#L1-L24`](../../../packages/shadcn/src/registry/context.ts#L1-L24) — per-URL header store

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Parser | [parser.ts:2-24](../../../packages/shadcn/src/registry/parser.ts#L2-L24) | `@acme/navbar` → `{registry: "@acme", item: "navbar"}` | tuple | regex anchors the namespace grammar |
| 2 | Config | [builder.ts:36-44](../../../packages/shadcn/src/registry/builder.ts#L36-L44) | look up `@acme` in `{...BUILTIN_REGISTRIES, ...config.registries}` | registry config (string or `{url, params, headers}`) | **investigate:** spread order lets user config shadow `@shadcn`, but [constants.ts:42](../../../packages/shadcn/src/registry/constants.ts#L42) claims builtins "cannot be overridden" |
| 3 | URL | [builder.ts:52-76](../../../packages/shadcn/src/registry/builder.ts#L52-L76) | replace `{name}`/`{style}` placeholders, expand `${ENV}` in URL and params | URL string | env expansion means tokens can ride query params |
| 4 | Headers | [builder.ts:78-96, 120-140](../../../packages/shadcn/src/registry/builder.ts#L78-L96) | expand `${TOKEN}` in header values; drop headers whose env vars didn't resolve | `Record<string,string>` | missing env var → header silently omitted → server returns 401 |
| 5 | Context | [context.ts:9-14](../../../packages/shadcn/src/registry/context.ts#L9-L14) | headers stored in a **module-level mutable map keyed by URL** | `{[url]: headers}` | shared mutable state; fine for one-shot CLI, riskier in the long-lived MCP server |
| 6 | Fetch | [fetcher.ts:52-65](../../../packages/shadcn/src/registry/fetcher.ts#L52-L65) | headers attached only for the exact URL | HTTP request | keying by URL prevents token leakage to other hosts |
| 7 | Errors | [fetcher.ts:67-116](../../../packages/shadcn/src/registry/fetcher.ts#L67-L116) | 401/403/404/410 map to typed errors; body parsed per RFC 7807 | typed Error classes | good UX depends on servers following the contract |

Validation and authorization: registry config validated by [`registryConfigItemSchema`](../../../packages/shadcn/src/registry/schema.ts#L6-L19) (URL must contain `{name}`); this *is* the authorization flow — the CLI authenticates to registries, never the reverse.

Tests: [`builder.test.ts`](../../../packages/shadcn/src/registry/builder.test.ts) (480 lines), [`env.test.ts`](../../../packages/shadcn/src/registry/env.test.ts), integration [`registries.test.ts`](../../../packages/tests/src/tests/registries.test.ts).

What juniors usually miss: `${VAR}` expanding to empty string ([env.ts:2](../../../packages/shadcn/src/registry/env.ts#L2)) is *silent*; the guard at [builder.ts:120-140](../../../packages/shadcn/src/registry/builder.ts#L120-L140) turns "misconfigured token" into "no header sent," which surfaces as a confusing 401.
What seniors notice: secrets live in env, config commits only `${TOKEN}` placeholders — the same pattern as CI secrets; and the header store is scoped per-URL, which is the least-privilege choice.

Interview angle: "How would you add authenticated private registries to a package manager?" — you can describe an implemented answer including its failure mode.

Drill: write the `components.json` `registries` entry for a private registry needing `Authorization: Bearer ${ACME_TOKEN}` plus a `team` query param, then trace which lines expand each part.
Self-grade — Basic: valid config shape. Solid: knows where expansion happens and when the header is dropped. Strong: explains why headers are keyed by URL and what could go wrong if they weren't.

---

## Flow 4: Registry build pipeline — the "background job" of this repo

Why this flow matters: nothing the CLI downloads is handwritten JSON. A 1,344-line build script compiles authored TSX + style CSS into every `public/r/**.json` artifact. This is the repo's ETL/batch flow — the closest thing to a worker system.

Open these files first:
- [`apps/v4/scripts/build-registry.mts#L26-L58`](../../../apps/v4/scripts/build-registry.mts#L26-L58) — the pipeline's own 9-step doc comment (read it; it's the map)
- [`apps/v4/registry.json`](../../../apps/v4/registry.json) and [`apps/v4/registry/bases`](../../../apps/v4/registry/bases) — inputs

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Build | [build-registry.mts:60-67](../../../apps/v4/scripts/build-registry.mts#L60-L67) | cartesian product `BASES × STYLES` → style combinations (`base-nova`, `radix-nova`, …) | `{base, style, name}` | combinatorial output growth |
| 2 | Build | [build-registry.mts:69-76](../../../apps/v4/scripts/build-registry.mts#L69-L76) | concurrency limits derived from `availableParallelism()` | ints | unbounded parallelism would exhaust FDs/CPU |
| 3 | Cache | [build-registry.mts:77-99](../../../apps/v4/scripts/build-registry.mts#L77-L99) | content-hash transform cache under `node_modules/.cache/build-registry`, versioned by `TRANSFORM_CACHE_VERSION = "3"` | manifest map | stale cache → bump the version constant |
| 4 | Transform | imports at [build-registry.mts:10-16](../../../apps/v4/scripts/build-registry.mts#L10-L16) | reuses the CLI's own exported transforms (`shadcn/utils`) to restyle source per combination | TSX text | site and CLI share one transform implementation — single source of truth |
| 5 | Export | via `shadcn build` command: [packages/shadcn/src/commands/build.ts#L56-L95](../../../packages/shadcn/src/commands/build.ts#L56-L95) | each item's files inlined as `content`, validated, written to `public/r/<name>.json` | registry item JSON | invalid item is *skipped with a log*, not a build failure ([72-80](../../../packages/shadcn/src/commands/build.ts#L72-L80)) |
| 6 | Runtime index | [apps/v4/registry/__index__.tsx](../../../apps/v4/registry/__index__.tsx) (generated) | lazy React component map for live previews | generated TSX | generated files — never hand-edit (marked by `__` convention) |

Persistence and side effects: writes generated `__index__.tsx` files, `styles/<style>/ui/*`, and `public/r/*`; cleans temp trees afterward (step 9 of the doc comment).

Tests that cover it: indirectly, everything — `pnpm test` ([package.json:40](../../../package.json#L40)) rebuilds the registry before starting the server, and CI's [validate-registries.yml](../../../.github/workflows/validate-registries.yml) runs schema validation ([validate-registries.mts](../../../apps/v4/scripts/validate-registries.mts)).

What juniors usually miss: `public/r/*` files are build artifacts; editing them is editing a compiled binary.
What seniors notice: the cache-version constant is a manual invalidation lever (blast radius: silent stale output); and skip-on-invalid in step 5 trades build robustness for the risk of silently missing items.

Interview angle: "Design a build pipeline with caching" — you can cite content-hash keys, explicit version busting, and bounded concurrency from real code.

Drill: predict what happens to `public/r/styles/*/button.json` if you edit `registry/bases/radix/ui/button.tsx` but not the cache version. Then find which hash input catches it.
Self-grade — Basic: knows to rerun `registry:build`. Solid: explains input-hash → cache hit/miss. Strong: explains when you'd need to bump `TRANSFORM_CACHE_VERSION` (transform *logic* changed, inputs didn't).

---

## Flow 5: Docs page → live preview — the UI flow

Why this flow matters: it's the repo's showcase of React Server Components done deliberately: static-render everything, hydrate only the interactive shell.

Open these files first:
- [`apps/v4/app/(app)/docs/[[...slug]]/page.tsx#L16-L87`](../../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx#L16-L87)
- [`apps/v4/components/component-preview.tsx#L8-L110`](../../../apps/v4/components/component-preview.tsx#L8-L110)

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Router | [page.tsx:16-22](../../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx#L16-L22) | `force-static` + `generateStaticParams` — every docs URL prerendered at build | params list | new page = rebuild required (`dynamicParams = false`) |
| 2 | Content | [page.tsx:72-87](../../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx#L72-L87) | fumadocs `source.getPage(slug)`; MDX body is a React component | `page.data` | `notFound()` on miss — contract with the 404 boundary |
| 3 | MDX | [apps/v4/mdx-components.tsx](../../../apps/v4/mdx-components.tsx) | MDX tags map to components incl. `ComponentPreview` | component map | — |
| 4 | Server comp | [component-preview.tsx:69-89](../../../apps/v4/components/component-preview.tsx#L69-L89) | `getRegistryComponent(name, styleName)` from generated index; graceful "not found" fallback ([71-81](../../../apps/v4/components/component-preview.tsx#L71-L81)) | `React.ComponentType` | name typo fails soft, at render |
| 5 | Cache | [lib/registry.ts:16-19, 125-188](../../../apps/v4/lib/registry.ts#L125-L188) | item + file contents read from disk, LRU-cached (500 entries, 5 min TTL) | registry item | dev-server staleness bounded by TTL |
| 6 | Client comp | [component-preview-tabs.tsx:1,48](../../../apps/v4/components/component-preview-tabs.tsx#L48) | `"use client"`; `useState` only for the mobile code toggle | boolean state | server/client boundary passes rendered `source` as a prop — no source code ships in the client bundle as data |
| 7 | Blocks | [component-preview.tsx:32-67](../../../apps/v4/components/component-preview.tsx#L32-L67) | full blocks render in an `<iframe src="/view/...">` with pre-captured PNGs for mobile | iframe | isolation: block CSS can't leak into docs chrome |

Tests: none direct (UI is verified by capture scripts [capture-registry.mts](../../../apps/v4/scripts/capture-registry.mts) and reviewers' eyes). "No direct coverage found" — say exactly that in a review.

What juniors usually miss: `ComponentPreview` is a server component *because it has no hooks* — the split isn't file-organizational, it's capability-driven.
What seniors notice: the code viewer receives pre-highlighted server-rendered nodes as children/props, so shiki never ships to the browser; and the iframe boundary is a deliberate CSS blast-radius control.

Interview angle: "Where do you put the server/client boundary in RSC?" — answer with this exact composition: server parent renders heavy content, client child owns one boolean.

Drill: list every piece of state in Flow 5 and where it lives (build-time, LRU cache, React state).
Self-grade — Basic: finds the one `useState`. Solid: explains why source highlighting is server-side. Strong: articulates the iframe tradeoff (isolation vs extra document per preview).

---

## Flow 6: MCP tool call — the API flow

Why this flow matters: the CLI doubles as an MCP server so AI agents can search registries and get install commands. It's the repo's only long-lived server process and its cleanest API-design specimen.

Open these files first:
- [`packages/shadcn/src/mcp/index.ts#L20-L120`](../../../packages/shadcn/src/mcp/index.ts#L20-L120) — server + tool schemas
- [`packages/shadcn/src/mcp/utils.ts#L23-L79`](../../../packages/shadcn/src/mcp/utils.ts#L23-L79) — response formatting

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Server | [mcp/index.ts:20-31](../../../packages/shadcn/src/mcp/index.ts#L20-L31) | `@modelcontextprotocol/sdk` server named "shadcn" | MCP handshake | — |
| 2 | Contract | [mcp/index.ts:33-120](../../../packages/shadcn/src/mcp/index.ts#L33-L120) | tools declared with zod → JSON Schema (`zodToJsonSchema`) | tool list | descriptions are the API docs an LLM reads — they steer agent behavior |
| 3 | Search | [registry/search.ts:8-62](../../../packages/shadcn/src/registry/search.ts#L8-L62) | fetch registry indexes, fuzzysort over name+description, offset/limit pagination | `searchResultsSchema` | in-memory search: fine for hundreds of items, not thousands |
| 4 | Format | [mcp/utils.ts:23-79](../../../packages/shadcn/src/mcp/utils.ts#L23-L79) | text response embeds a ready-to-run `add` command and next-page offset | markdown-ish text | output *is* the UX; pagination hint teaches the agent to paginate |
| 5 | Reuse | [mcp/utils.ts:8-11](../../../packages/shadcn/src/mcp/utils.ts#L8-L11) | responses tell the agent to run `npx shadcn@latest add ...` — the MCP server doesn't write files itself | command string | side effects delegated to the CLI = smaller trust surface |

Validation and authorization: tool inputs validated by the declared schemas; registry auth reuses Flow 3 verbatim (`getMcpConfig` → `getRegistriesConfig`, [mcp/utils.ts:13-21](../../../packages/shadcn/src/mcp/utils.ts#L13-L21)).

Tests: unit tests around search ([search.test.ts](../../../packages/shadcn/src/registry/search.test.ts), 655 lines). MCP handler layer: no direct coverage found.

What juniors usually miss: pagination is part of the *contract*, not an optimization — `hasMore` + offset hints ([search.ts:51-58](../../../packages/shadcn/src/registry/search.ts#L51-L58), [mcp/utils.ts:72-76](../../../packages/shadcn/src/mcp/utils.ts#L72-L76)).
What seniors notice: the server is read-only by design; and because it's long-lived, module-level state from Flows 2-3 (registry context, promise cache) now has a longer lifetime than the CLI authors originally assumed — a **consistency** question worth raising.

Interview angle: "Design an API for machine consumers" — schema-declared inputs, self-describing pagination, and delegating side effects are three mid-level talking points with anchors.

Drill: write the JSON a client sends to call `search_items_in_registries` for "date picker" in `@shadcn`, and the shape of the response text.
Self-grade — Basic: valid params. Solid: includes pagination fields. Strong: explains why the response embeds an add command instead of the server installing directly.

---

## Flow 7: Integration test run — the testing/CI flow

Why this flow matters: the test architecture *is* the deployment architecture in miniature: build the registry, serve it, run the real binary against real fixture projects.

Open these files first:
- [`package.json#L39-L42`](../../../package.json#L39-L42) — `test` script choreography
- [`packages/tests/src/utils/helpers.ts#L30-L96`](../../../packages/tests/src/utils/helpers.ts#L30-L96) — how tests invoke the CLI

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Script | [package.json:40](../../../package.json#L40) | `registry:build` → `start-server-and-test v4:dev :4000 test:dev` | shell pipeline | test correctness depends on fresh registry build |
| 2 | CI | [test.yml:11-13, 42-48](../../../.github/workflows/test.yml#L42-L48) | Node 22 + pnpm 9.0.6 + Bun; `pnpm test` on every PR | — | three runtimes to keep in sync |
| 3 | Fixture | [helpers.ts:18-28](../../../packages/tests/src/utils/helpers.ts#L18-L28) | copy `fixtures/next-app` to a temp dir named with pid+uuid | dir path | unique dirs = parallel-safe **isolation** |
| 4 | Exec | [helpers.ts:30-67](../../../packages/tests/src/utils/helpers.ts#L30-L67) | `execa node dist/index.js <args>` with `CI=true`, `FORCE_COLOR=0`, 60s timeout, `reject: false` | `{stdout, stderr, exitCode}` | testing the built artifact, not the TS source — build staleness can confuse you |
| 5 | Env | [helpers.ts:82-89](../../../packages/tests/src/utils/helpers.ts#L82-L89) | `REGISTRY_URL=http://localhost:4000/r`, `SHADCN_TEMPLATE_DIR` | env | same env seam as dev (Flow 1's boundary, reused) |
| 6 | Assert | [add.test.ts:29-46](../../../packages/tests/src/tests/add.test.ts#L29-L46) | assert files exist / CSS contains properties ([cssHasProperties, helpers.ts:98-115](../../../packages/tests/src/utils/helpers.ts#L98-L115)) | booleans | behavioral assertions, not snapshots — resilient to formatting churn |

What juniors usually miss: `reject: false` — tests assert on exit codes explicitly instead of letting a nonzero code throw, which makes failure output readable.
What seniors notice: this suite tests through the **public contract** (argv in, files out), so internal refactors don't break it; the cost is speed and a mandatory server.

Interview angle: "Unit vs integration — where do you spend budget?" This repo's answer: heavy unit tests for graph logic (resolver), heavy integration for I/O orchestration, near-zero UI tests. Defend or critique it.

Drill: write (on paper) an integration test that `add` refuses a registry item whose file target is `../evil.ts`. Which helper creates the fixture? What do you assert?
Self-grade — Basic: uses `createFixtureTestDirectory` + `npxShadcn`. Solid: asserts exit code ≠ 0 and file absent outside cwd. Strong: notes you need a *local* registry payload fixture to serve the hostile item ([fixtures/registry](../../../packages/tests/fixtures/registry)).

---

## Flow 8: `.env` merge — the persistence-with-a-merge-policy flow

Why this flow matters: smallest flow in the repo with the clearest **idempotency** lesson: registry items can declare `envVars`, and the updater must add missing keys without ever clobbering user secrets.

Open these files first:
- [`update-env-vars.ts#L15-L108`](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L15-L108)

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Schema | [schema.ts:143](../../../packages/shadcn/src/registry/schema.ts#L143) | `envVars` is `Record<string,string>` on a registry item | record | registry declares *defaults*, not values |
| 2 | Locate | [update-env-vars.ts:41-47](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L41-L47) | prefer existing env file, else `.env.local` | path | respects project convention |
| 3 | Merge | [update-env-vars.ts:61-81](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L61-L81) | `getNewEnvKeys` computes only *new* keys; existing values untouched; write skipped entirely when nothing is new | string content | **idempotent**: run twice, second run is a no-op |
| 4 | Report | [update-env-vars.ts:70-78](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L70-L78) | prints exactly which keys were added | log lines | visibility of side effects |

What juniors usually miss: the "skip write when no new keys" branch is what makes repeated `add` runs safe.
What seniors notice: every updater in Flow 1 step 8 has its *own* merge policy (env: add-only; CSS vars: prompt-gated overwrite; deps: install). Consistency of policy across updaters is a real review question.

Interview angle: "What does idempotency mean outside HTTP?" — this file is a 108-line answer.

Drill: predict the output of adding an item with `envVars: {API_URL: "http://x"}` twice in a row, then once after the user edited `API_URL`. Verify against the code.
Self-grade — Basic: no duplicate key. Solid: user's edited value survives. Strong: names the exact function enforcing it (`getNewEnvKeys`) and proposes the regression test.
