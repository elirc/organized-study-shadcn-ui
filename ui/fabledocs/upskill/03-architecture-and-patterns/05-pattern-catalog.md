# Pattern Catalog

Sixteen patterns this repo actually uses, each with real anchors. The goal is **recognition** — seeing the shape in any codebase — not name-dropping. Each card ends with the interview question it answers.

---

## Pattern 1: Schema-first contract (zod as the source of truth)

Problem it solves: two independent programs (CLI and website) plus thousands of third-party registries must agree on one data shape without sharing a database.
General shape: define the shape once as a runtime validator, derive static types from it, re-validate at every trust boundary.
Real example: [`packages/shadcn/src/registry/schema.ts#L158-L207`](../../../packages/shadcn/src/registry/schema.ts#L158-L207) — `registryItemSchema` with `export type RegistryItem = z.infer<...>`.
Second example: the site consumes the same schema via the package export — [`apps/v4/lib/blocks.ts#L3`](../../../apps/v4/lib/blocks.ts#L3) imports from `shadcn/schema` ([exports map, packages/shadcn/package.json:39-42](../../../packages/shadcn/package.json#L39-L42)).
Why this implementation works: `parse()` at boundaries ([resolver.ts:82-84](../../../packages/shadcn/src/registry/resolver.ts#L82-L84), [build.ts:72](../../../packages/shadcn/src/commands/build.ts#L72)) means garbage from the network dies with a named error instead of surfacing as `undefined is not a function` five layers later. The comment at [schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4) admits the weak spot: a *second* copy of the schema lives as JSON Schema for editors and must be hand-synced.
Failure modes: schema drift between publisher and consumer; overly strict schemas breaking old registries (why fields are `.optional()` everywhere).
Use it when: any boundary where data crosses process/network lines. Avoid it when: internal function calls in one module — types suffice, runtime parsing is overhead.
Interview angle: "How do you keep API contracts in sync between services?" (vocabulary: **contract**, **boundary**.)
Drill: find a third place `registryItemSchema.parse` runs. (Hint: local files — [fetcher.ts:147](../../../packages/shadcn/src/registry/fetcher.ts#L147).)

## Pattern 2: Discriminated unions for polymorphic data

Problem it solves: registry items are mostly alike, but `registry:base` carries `config` and `registry:font` carries `font`; files of type `registry:file`/`registry:page` *require* a `target`, others don't.
General shape: a `type` tag field selects which schema variant applies; the type system then narrows automatically.
Real example: [`schema.ts#L179-L191`](../../../packages/shadcn/src/registry/schema.ts#L179-L191) — `z.discriminatedUnion("type", [...])`.
Second example: [`schema.ts#L100-L114`](../../../packages/shadcn/src/registry/schema.ts#L100-L114) — file schema where `target` requiredness depends on the tag.
Why this implementation works: "a page must say where it goes" is enforced by the *schema*, not by an `if` deep in the updater. Invalid states are unrepresentable.
Failure modes: forgetting to extend the union when adding a type; consumers switch-ing on the tag without exhaustiveness checks.
Use it when: variants share most fields but differ in a few required ones. Avoid it when: variants share nothing — separate types are clearer.
Interview angle: classic TS question "how do you model a union of shapes and narrow it?" — answer with `target` requiredness, a real constraint.
Drill: add (on paper) a `registry:script` variant requiring a `shell` field. Which two schemas change?

## Pattern 3: Promise-as-cache-value (request deduplication)

Problem it solves: resolving a dependency tree requests the same URL many times, sometimes *concurrently* (`Promise.all`).
General shape: cache the *promise* before awaiting, so the second caller awaits the same in-flight request instead of firing a duplicate.
Real example: [`fetcher.ts#L24, L45-L51, L121-L124`](../../../packages/shadcn/src/registry/fetcher.ts#L45-L51) — `registryCache.set(url, fetchPromise)` before the response resolves.
Second example: [`apps/v4/lib/registry.ts#L16-L19, L125-L188`](../../../apps/v4/lib/registry.ts#L125-L188) — the site's variant caches *values* in an LRU with TTL instead; comparing the two teaches when each fits.
Why this implementation works: dedupes concurrent fetches with zero locking — the event loop is the lock.
Failure modes: a **rejected** promise stays cached, so one transient network blip poisons that URL for the process lifetime. Harmless in a 2-second CLI run; a real question for the long-lived MCP server (flagged in the [risk register](../09-reference/risk-register.md)). No TTL, no size bound.
Use it when: read-heavy, short-lived, concurrent. Avoid it when: long-lived processes without eviction/rejection handling.
Interview angle: "How would you dedupe concurrent identical requests?" — the senior follow-up is always "what about failures?", and this repo hands you the exact caveat.
Drill: write the 4-line fix that evicts on rejection (`.catch(() => cache.delete(url))` — where exactly?).

## Pattern 4: Topological sort for install order

Problem it solves: dependencies must be installed before dependents; themes must apply before components consume their variables.
General shape: build a graph, Kahn's algorithm (in-degree queue), plus a domain-specific post-sort.
Real example: [`resolver.ts#L622-L743`](../../../packages/shadcn/src/registry/resolver.ts#L622-L743) — `topologicalSortRegistryItems`.
Second example: theme-first stable partition after the sort, [`resolver.ts#L294-L302`](../../../packages/shadcn/src/registry/resolver.ts#L294-L302).
Why this implementation works: items are keyed by `name::sha256(source)` ([578-590](../../../packages/shadcn/src/registry/resolver.ts#L578-L590)) so identical names from different registries stay distinct nodes.
Failure modes: cycles — handled by *appending* unsorted leftovers rather than erroring ([722-740](../../../packages/shadcn/src/registry/resolver.ts#L722-L740)): availability over strictness, silently arbitrary order.
Use it when: any "X before Y" constraint set — migrations, task runners, module bundlers. Avoid it when: order doesn't matter — sorting is complexity you pay forever.
Interview angle: the rare chance to answer an algorithms question ("order tasks with dependencies") with production code you can critique.
Drill: what output does the fallback produce for A→B→A? Trace it.

## Pattern 5: Pipeline of single-purpose transformers

Problem it solves: fetched source must be adapted many independent ways (aliases, RSC directive, icons, prefix, RTL) without one 1,000-line function.
General shape: an ordered array of `(sourceFile, opts) => sourceFile` steps folded over shared mutable AST state.
Real example: [`transformers/index.ts#L43-L72`](../../../packages/shadcn/src/utils/transformers/index.ts#L43-L72) — default chain `transformImport → transformRsc → transformCssVars → transformTwPrefixes → transformRtl → transformIcons → transformCleanup`.
Second example: `updateFiles` composes a *different* chain including font/menu/asChild transforms ([update-files.ts imports, L24-L35](../../../packages/shadcn/src/utils/updaters/update-files.ts#L24-L35)).
Why this implementation works: each transformer is independently unit-testable (see the `transform-*.test.ts` siblings) and the chain is data, so callers customize it.
Failure modes: hidden order dependencies (cleanup must run last); shared mutable `sourceFile` means a bad step corrupts everyone downstream.
Use it when: N independent rewrites of one document. Avoid it when: steps need to communicate — a pipeline that passes notes becomes a state machine in disguise.
Interview angle: "middleware/plugin architecture" questions — same shape as Express middleware, Babel plugins, PostCSS.
Drill: write a no-op transformer's signature from [`Transformer`](../../../packages/shadcn/src/utils/transformers/index.ts#L28-L32) and say where in the chain a "strip console.log" step must go and why.

## Pattern 6: AST rewriting over regex (and its regex counter-example)

Problem it solves: safely editing *code* you didn't write.
General shape: parse to AST (ts-morph), mutate nodes, print — instead of string surgery.
Real example: the entire [`transformers/`](../../../packages/shadcn/src/utils/transformers) directory operates on `SourceFile` nodes ([index.ts:55-61](../../../packages/shadcn/src/utils/transformers/index.ts#L55-L61)).
Second example — the deliberate contrast: the docs site rewrites imports with **regex** in [`apps/v4/lib/registry.ts#L252-L286`](../../../apps/v4/lib/registry.ts#L252-L286) (`fixImport`), and does `replaceAll("export default", "export")` in [190-203](../../../apps/v4/lib/registry.ts#L190-L203).
Why both exist: the CLI writes into *arbitrary user projects* — correctness is paramount. The site rewrites *its own known corpus* for display — regex is faster to build and failure is cosmetic. Same problem, different blast radius, different tool. This pairing is the best judgment lesson in the repo.
Failure modes: regex version breaks on the string `"export default"` inside a template literal; AST version costs a parser dependency and is slower.
Use it when (AST): output correctness matters or input is unbounded. Use regex when: input is your own, failure is visible and cheap.
Interview angle: "Would you use a regex for this?" — the strong answer names blast radius, not dogma.
Drill: construct one real TSX snippet `fixImport` would mangle. Check the regexes at [264](../../../apps/v4/lib/registry.ts#L264).

## Pattern 7: Preflight checks (fail fast, fail together)

Problem it solves: half-completed operations are worse than refused ones.
General shape: validate all preconditions up front, return an error *record* (not the first error), then act.
Real example: [`src/preflights/preflight-add.ts`](../../../packages/shadcn/src/preflights/preflight-add.ts) consumed at [add.ts:157](../../../packages/shadcn/src/commands/add.ts#L157) — `errors[ERRORS.MISSING_CONFIG]` triggers an interactive recovery, `errors[ERRORS.MISSING_DIR_OR_EMPTY_PROJECT]` triggers project scaffolding ([add.ts:215-259](../../../packages/shadcn/src/commands/add.ts#L215-L259)).
Second example: one preflight per command in [`src/preflights/`](../../../packages/shadcn/src/preflights) — the convention *is* the pattern.
Why this implementation works: keyed error records let the caller pattern-match on failure kind and offer recovery instead of dying.
Failure modes: preflight and action drift apart (TOCTOU — the world changes between check and act).
Use it when: multi-step side-effecting operations. Avoid it when: single atomic op — just try it and handle the error.
Interview angle: "How do you make a destructive CLI safe?" Preflight + prompt + `--yes` escape hatch is the standard triad.
Drill: list the error keys in [`src/utils/errors.ts`](../../../packages/shadcn/src/utils/errors.ts) and which command handles each.

## Pattern 8: Typed error hierarchy at the boundary

Problem it solves: "fetch failed" is useless; users need *which registry, which item, what to do*.
General shape: one error subclass per failure meaning; boundary code maps transport status → typed error; top-level handler renders them.
Real example: [`registry/errors.ts`](../../../packages/shadcn/src/registry/errors.ts) (383 lines of error classes) mapped from HTTP status at [fetcher.ts:95-115](../../../packages/shadcn/src/registry/fetcher.ts#L95-L115) — 401 → `RegistryUnauthorizedError`, 410 → `RegistryGoneError`, etc.
Second example: server-provided detail parsed per **RFC 7807** ([fetcher.ts:70-92](../../../packages/shadcn/src/registry/fetcher.ts#L70-L92)) and folded into the message.
Why this implementation works: `handleError` ([utils/handle-error.ts](../../../packages/shadcn/src/utils/handle-error.ts)) can render actionable guidance per class; tests can assert on error *type* instead of message text.
Failure modes: error classes multiplying without consumers; swallowing typed errors into generic catch blocks (see [resolver.ts:464-467](../../../packages/shadcn/src/registry/resolver.ts#L464-L467) doing exactly that, deliberately).
Interview angle: "How do you design error handling across a network boundary?" — mention RFC 7807 and watch the interviewer sit up.
Drill: which status codes get typed errors, and what does everything else become? ([fetcher.ts:111-115](../../../packages/shadcn/src/registry/fetcher.ts#L111-L115).)

## Pattern 9: Defense-in-depth input sanitization

Problem it solves: registry JSON declares file targets — a hostile registry could write to `~/.ssh/authorized_keys`.
General shape: multiple independent rejection layers, each sufficient alone: null bytes, iterative URL-decoding, traversal patterns, control chars, drive letters, containment resolution.
Real example: [`is-safe-target.ts#L3-L98`](../../../packages/shadcn/src/utils/is-safe-target.ts#L3-L98), enforced at [add-components.ts:447-462](../../../packages/shadcn/src/utils/add-components.ts#L447-L462) *before any file writes*.
Second example: the decode-until-stable loop ([12-22](../../../packages/shadcn/src/utils/is-safe-target.ts#L12-L22)) defeats double-encoding (`%252e%252e`).
Why this implementation works: layered checks mean one bypass isn't enough; the `[...slug]` allowance ([31-35](../../../packages/shadcn/src/utils/is-safe-target.ts#L31-L35)) shows real-world tension between safety and framework conventions.
Failure modes: allow-list exceptions become bypass surface; **possible risk (investigate)**: the Windows drive-letter branch ([79-84](../../../packages/shadcn/src/utils/is-safe-target.ts#L79-L84)) uses `startsWith(cwd)` without a trailing separator — `C:\app2` passes for cwd `C:\app`. See [risk register](../09-reference/risk-register.md).
Interview angle: path traversal is a top-5 security interview topic; you can cite an implementation *and* a subtle residual weakness — that's a senior answer.
Drill: write 6 attack strings and predict which layer rejects each.

## Pattern 10: Environment variable expansion for secrets

Problem it solves: `components.json` is committed; registry tokens must not be.
General shape: config stores `${TOKEN}` placeholders; expansion happens at use time from process env; unresolved placeholders drop the header entirely.
Real example: [`env.ts#L1-L3`](../../../packages/shadcn/src/registry/env.ts#L1-L3) + [`builder.ts#L78-L96, L120-L140`](../../../packages/shadcn/src/registry/builder.ts#L78-L96).
Second example: `.env` files loaded per-cwd before commands run ([add.ts:71](../../../packages/shadcn/src/commands/add.ts#L71), [`env-loader.ts`](../../../packages/shadcn/src/utils/env-loader.ts)).
Failure modes: silent empty-string expansion ([env.ts:2](../../../packages/shadcn/src/registry/env.ts#L2)) → header dropped → opaque 401; no warning names the missing var.
Interview angle: "Where do secrets live in a CLI tool?" — same pattern as CI `${{ secrets.X }}`.
Drill: propose the one-line UX improvement (warn with `extractEnvVars` — the helper already exists at [env.ts:5-15](../../../packages/shadcn/src/registry/env.ts#L5-L15) and is begging to be used).

## Pattern 11: Copy-source distribution (the whole product as a pattern)

Problem it solves: npm-installed UI libraries can't be customized without forking; version upgrades fight local patches.
General shape: distribute *source* + a compiler that adapts it to the target project; the user owns the result. **Ownership** transfers at install time.
Real example: the registry item format carries full file contents ([build.ts:64-69](../../../packages/shadcn/src/commands/build.ts#L64-L69) inlines them at build time); transforms adapt them (Pattern 5).
Second example: `diff` exists precisely because ownership transfer breaks the update channel — [`commands/diff.ts`](../../../packages/shadcn/src/commands/diff.ts) compares your copy to upstream (not read in depth; treat as a pointer).
Why this works: the tradeoff is explicit — you gain unlimited customization, you lose automatic upgrades. The CLI mitigates with `diff` and `--overwrite` rather than pretending the cost doesn't exist.
Interview angle: "Library vs copy-paste vs framework" tradeoff questions; also the strongest *system-design story* in the repo ([08/04](../08-interview-prep/04-system-design-from-this-repo.md)).
Drill: argue both sides in 60 seconds each, aloud.

## Pattern 12: Static artifact as API (registry on a CDN)

Problem it solves: serving component JSON to millions of installs without running a backend.
General shape: precompute every response at build time; "API" = files at predictable paths (`/r/styles/{style}/{name}.json`).
Real example: [`BUILTIN_REGISTRIES`](../../../packages/shadcn/src/registry/constants.ts#L43-L45) is a URL *template*, and the build pipeline (Flow 4, [build-registry.mts:26-58](../../../apps/v4/scripts/build-registry.mts#L26-L58)) emits the files.
Second example: content negotiation still exists — the CLI sends `Accept: application/vnd.shadcn.v1+json` ([fetcher.ts:54](../../../packages/shadcn/src/registry/fetcher.ts#L54)), a versioned media type reserved for future evolution.
Failure modes: no per-request logic (no auth, no counting, no A/B) on the free tier of this design; build latency = publish latency.
Interview angle: "When don't you need a server?" — the strongest cost/latency/availability answer you can give with receipts.
Drill: list three features that would force this design to grow a real API server (private per-user registries, install analytics, server-side search at scale).

## Pattern 13: Generated index files (`__index__`) for runtime lookup

Problem it solves: the site must render any of hundreds of demos by name without a bundler-hostile dynamic `import(variable)`.
General shape: a build step emits a static map `{name → {component: lazy(...), files, meta}}`; runtime does object lookup.
Real example: [`apps/v4/registry/__index__.tsx`](../../../apps/v4/registry/__index__.tsx) consumed by [`lib/registry.ts#L9-L11, L48-L65`](../../../apps/v4/lib/registry.ts#L48-L65).
Second example: [`apps/v4/lib/blocks.ts#L28-L53`](../../../apps/v4/lib/blocks.ts#L28-L53) merges base registries with the styles index for block listings.
Why this implementation works: the dunder naming (`__index__`) marks generated-don't-edit; lookups stay type-safe and tree-shake-able.
Failure modes: editing generated files (lost on next build); index drifting from source when the build isn't run — hence `registry:build` runs before dev/test.
Interview angle: "How do you dynamically load one of N components in a bundled app?" — codegen'd static maps is the production-grade answer.
Drill: find where `getRegistryComponent` falls back from demo index to style index ([lib/registry.ts:94-101](../../../apps/v4/lib/registry.ts#L94-L101)) and explain the precedence.

## Pattern 14: Variant-driven components (cva + Slot + data-attributes)

Problem it solves: one Button, six variants × nine sizes, polymorphic rendering, styleable by consumers.
General shape: `cva` maps variant props → class strings; `asChild` + `Slot` lets the button *become* its child (a link) while keeping behavior; `data-slot`/`data-variant` attributes expose semantic hooks for CSS.
Real example: [`apps/v4/registry/new-york-v4/ui/button.tsx#L7-L62`](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L7-L62).
Second example: `data-slot="component-preview"` on site components ([component-preview-tabs.tsx:53](../../../apps/v4/components/component-preview-tabs.tsx#L53)) — same idiom at app level.
Why this implementation works: variants are a closed, typed vocabulary (`VariantProps<typeof buttonVariants>`) — design decisions encoded as types.
Failure modes: `asChild` with multiple children throws at runtime; class-merge conflicts solved by `cn`/tailwind-merge, which has its own precedence rules.
Interview angle: the #1 "how does shadcn actually work" frontend question; explain Slot in one sentence: *it merges props onto the child instead of rendering a wrapper*.
Drill: write `<Button asChild><a href="/x">Go</a></Button>` output HTML from memory, then verify by reading Slot's contract.

## Pattern 15: Interactive prompt with non-interactive escape hatches

Problem it solves: a CLI must serve humans (prompts) and CI (flags) with one codebase.
General shape: every prompt is guarded by a flag check; destructive paths default to prompting; `--yes`/`--silent`/`--defaults` bypass.
Real example: style/theme overwrite confirmation gated on `!options.yes && !isDryRun` ([add.ts:112-134](../../../packages/shadcn/src/commands/add.ts#L112-L134)).
Second example: tests run with `CI=true` env and pass `--defaults`/`input` ([helpers.ts:40-51](../../../packages/tests/src/utils/helpers.ts#L40-L51), [add.test.ts:31-33](../../../packages/tests/src/tests/add.test.ts#L31-L33)).
Failure modes: a new prompt without a flag guard hangs CI forever — the classic regression; timeout in test helper (60s) is the tripwire.
Interview angle: "How do you design CLI UX?" — prompts, flags, dry-run (`--dry-run`/`--diff`/`--view` at [add.ts:60-62, 277-299](../../../packages/shadcn/src/commands/add.ts#L277-L299)) form the whole answer.
Drill: enumerate `add`'s flags and classify: behavior, output verbosity, safety bypass.

## Pattern 16: Deprecation as data

Problem it solves: retiring components (`toast` → `sonner`) without breaking old tutorials silently.
General shape: a declarative table of `{name, deprecatedBy, message}`; the command layer consults it and refuses with guidance.
Real example: [`constants.ts#L171-L184`](../../../packages/shadcn/src/registry/constants.ts#L171-L184) enforced at [add.ts:141-155](../../../packages/shadcn/src/commands/add.ts#L141-L155) and filtered from selection prompts ([add.ts:328-334, 346-353](../../../packages/shadcn/src/commands/add.ts#L346-L353)).
Why this implementation works: policy lives in one table; three call sites consume it; adding a deprecation is a data change, not a logic change.
Failure modes: the gate only runs for Tailwind v4 projects ([add.ts:142](../../../packages/shadcn/src/commands/add.ts#L142)) — is that intentional scoping or a gap? Good "investigate" exercise.
Interview angle: "How do you sunset an API/component?" — deprecate loudly, point to the replacement, keep serving the old thing for a window.
Drill: trace what a v3-Tailwind user adding `toast` experiences versus a v4 user.
