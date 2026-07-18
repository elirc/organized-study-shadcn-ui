# Mid-Level Feature Tickets

Eleven cross-layer tickets. Each **requires a design note before implementation** (problem, approach, risk, rollback) — write it, then build. These touch registry + updaters + tests, or schema + build + docs, and each has a real risk/rollback section because that's the mid-level skill.

---

## Ticket 1: `--strict` mode that surfaces silent degradations

Difficulty: Medium — 1-2 days. Layers: registry, build, CLI, tests.
Story: As a registry author debugging a broken install, I want a `--strict` flag that turns silent failures loud: unresolved env vars, swallowed dependency-fetch errors, skipped invalid items.
Design note must cover: which silences to promote ([resolver.ts:464-467](../../../packages/shadcn/src/registry/resolver.ts#L464-L467), [env.ts:2](../../../packages/shadcn/src/registry/env.ts#L2) via [extractEnvVars](../../../packages/shadcn/src/registry/env.ts#L5-L15), [build.ts:72-80](../../../packages/shadcn/src/commands/build.ts#L72-L80)); how strict changes exit codes; noise mitigation (dedup per run).
Risk: noise; changing exit-code semantics could break scripts relying on exit 0 — so `--strict` is opt-in. Rollback: flag-gated, delete the flag.
Acceptance: golden-output tests per warning; `--strict` build exits nonzero if any item skipped.
Interview story potential: "I designed an opt-in strict mode that converted a codebase's quiet failure posture into diagnosable output without breaking existing scripts."

## Ticket 2: Warn-and-name for missing registry auth env vars

Difficulty: Medium — 4-8h. Layers: registry, tests. (Deeper version of junior Ticket 1.)
Story: unresolved `${VAR}` in headers/params should warn naming the var *and* the registry, at resolution time not just at fetch.
Design note: warn at [builder.ts:120-140](../../../packages/shadcn/src/registry/builder.ts#L120-L140) vs at config validation ([validator.ts](../../../packages/shadcn/src/registry/validator.ts)) — pick and justify; dedup across the many URLs of one registry.
Risk: warning on intentionally-optional headers. Rollback: pure additive logging.
Interview story potential: "I traced an auth failure to a silent env-expansion default and shipped a targeted warning + tests."

## Ticket 3: Fetch timeout with a clear error

Difficulty: Medium — 1 day. Layers: registry, tests.
Story: a hung registry connection should fail with `RegistryTimeoutError` after ~30s (configurable), not hang forever — especially under the MCP server.
Design note: AbortController wiring into [fetcher.ts:62-65](../../../packages/shadcn/src/registry/fetcher.ts#L62-L65); interaction with the promise cache (timed-out promise must evict — ties to Ticket 3 of juniors); new error class in [errors.ts](../../../packages/shadcn/src/registry/errors.ts).
Risk: too-aggressive timeout on slow networks; env override needed. Rollback: default timeout to off, opt-in.
Test: msw delayed response asserts timeout error + single cache entry cleared.
Interview story potential: "I added abortable timeouts to a fetch layer shared by a CLI and a long-lived server, handling the cache-eviction interaction."

## Ticket 4: `RegistrySession` — scope module state per operation

Difficulty: Hard — 2-3 days. Layers: registry (broad), MCP, tests. (This is critique P2.)
Story: replace module-level header context + fetch cache with a session object created per command / per MCP tool call, eliminating cross-call interleaving.
Design note: session shape; keep old module functions as delegating shims for one minor version; migration order (introduce session → route CLI → route MCP → deprecate shims).
Risk: subtle behavior change if any code relied on cross-command cache persistence (does it? investigate MCP). Rollback: shims mean revert = delete new call sites.
Test: **write the failing concurrency test first** — two sessions, different headers, interleaved awaits, assert no cross-talk (proving the current hazard); then make it pass.
Interview story potential: strongest in the repo — "I found a shared-mutable-state hazard exposed by a new long-lived consumer, proved it with a concurrency test, and refactored to per-operation sessions behind compatibility shims."

## Ticket 5: Generate registry-item JSON Schema from zod

Difficulty: Medium-Hard — 1-2 days. Layers: schema, build, CI. (Critique P1.)
Story: eliminate the hand-synced JSON Schema ([schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4)) by generating it from the zod source with `zod-to-json-schema` (already a dependency, [packages/shadcn/package.json:116](../../../packages/shadcn/package.json#L116)).
Design note: where the generator runs; CI diff-check to fail on drift; deleting the hand-edited file.
Risk: generated schema differs subtly from hand-written (editor tooling depends on exact shape) — snapshot and review the diff carefully. Rollback: keep both for one release.
Interview story potential: "I removed a hand-synced schema duplication by generating it from the single source of truth, with a CI drift guard."

## Ticket 6: Extract a v0-registry adapter

Difficulty: Medium — 1 day. Layers: registry, command, orchestration, tests. (Critique P4.)
Story: consolidate the `/chat/b/` special-casing scattered across [add.ts:256-258](../../../packages/shadcn/src/commands/add.ts#L256-L258), [add-components.ts:62-63](../../../packages/shadcn/src/utils/add-components.ts#L62-L63), [builder.ts:151-158](../../../packages/shadcn/src/registry/builder.ts#L151-L158) into one adapter module.
Design note: adapter API (isV0Url, normalizeV0Url, needsAppIndexUpdate); the three call sites delegate; nothing changes behaviorally.
Risk: missing a fourth hidden call site (grep `chat/b`). Rollback: pure refactor, revert cleanly.
Interview story potential: "I consolidated partner-specific logic smeared across three layers into one adapter, shrinking the change surface for future URL changes."

## Ticket 7: Support a `--registry` override flag on `search`/`add`

Difficulty: Medium — 1 day. Layers: command, registry, tests.
Story: let users target a registry ad hoc without editing `components.json`.
Design note: precedence vs config registries; auth (still env-based); how it flows into `configWithDefaults` ([config.ts:20-37](../../../packages/shadcn/src/registry/config.ts#L20-L37)).
Risk: security — an override could point at an unexpected host; ensure header scoping still applies. Rollback: flag-gated.
Interview story potential: "I added an ad-hoc registry override while preserving the per-URL credential scoping invariant."

## Ticket 8: Deduplicate identical `docs` in resolved trees

Difficulty: Medium — 4-8h. Layers: registry, tests. (Depth of junior Ticket 10.)
Story: [resolver.ts:319-324](../../../packages/shadcn/src/registry/resolver.ts#L319-L324) concatenates docs across items; installing a shared-dependency set repeats notices.
Design note: dedup exact blocks vs semantic dedup; where (during accumulation vs after).
Risk: dropping intentionally-repeated docs. Rollback: trivial.
Interview story potential: "I fixed duplicate install-notice output in a dependency resolver with a targeted, tested change."

## Ticket 9: Add `registry:script` item type (schema + resolver + updater)

Difficulty: Hard — 2-3 days. Layers: schema, resolver, updaters, build, docs, tests.
Story: a new item type that contributes a package.json script (e.g. a codegen step a component needs).
Design note: extend the discriminated union ([schema.ts:81-98, 179-191](../../../packages/shadcn/src/registry/schema.ts#L179-L191)); a new updater following the `updateEnvVars` shape (idempotent, add-only); build-side validation; docs + JSON Schema.
Risk: large surface; touching the item union affects every consumer; strong candidate for RFC-first ([07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md)) — a maintainer may reject scope. Rollback: additive optional type, but resolver/updater code is new.
Interview story potential: "I designed and shipped a new registry item type end to end — schema, resolver integration, an idempotent updater, and docs — after an RFC."

## Ticket 10: Framework detection for a new framework (e.g. SolidStart)

Difficulty: Medium-Hard — 1-2 days. Layers: project detection, frameworks, templates, tests.
Story: extend [get-project-info.ts:46-130](../../../packages/shadcn/src/utils/get-project-info.ts#L46-L130) + [frameworks.ts](../../../packages/shadcn/src/utils/frameworks.ts) to detect and support a new framework.
Design note: detection signal (config file glob at [get-project-info.ts:60-67](../../../packages/shadcn/src/utils/get-project-info.ts#L60-L67)); RSC/src-dir implications; a fixture app.
Risk: false-positive detection colliding with existing frameworks (order matters in the if-chain). Rollback: new branch, isolated.
Interview story potential: "I added first-class detection + a fixture for a new framework to a tool that adapts output per framework."

## Ticket 11: Dry-run diff for CSS variable changes

Difficulty: Medium-Hard — 1-2 days. Layers: updaters, dry-run, tests.
Story: `--diff` currently previews files; extend it to show CSS-variable changes a theme/style would make before the user confirms.
Design note: reuse [dry-run.ts](../../../packages/shadcn/src/utils/dry-run.ts) / [dry-run-formatter.ts](../../../packages/shadcn/src/utils/dry-run-formatter.ts); compute var-level diff from `tree.cssVars` vs existing.
Risk: CSS parsing complexity (postcss available); overwrite semantics must match the real path ([update-css-vars.ts](../../../packages/shadcn/src/utils/updaters/update-css-vars.ts)). Rollback: additive to dry-run only.
Interview story potential: "I extended a CLI's dry-run to preview destructive CSS-variable changes, closing a consent-visibility gap."

---

## Design-note template (use for every ticket above)

1. **Problem** — one sentence + the anchor(s) proving it.
2. **Approach** — the change, and one rejected alternative with why.
3. **Blast radius** — what could this break? which consumers?
4. **Test plan** — layer(s), specific assertions, the failing-test-first case if it's a fix.
5. **Rollback** — how a bad version is undone (flag? shim? additive-only?).
6. **Maintainer-rejection risks** — the strongest argument *against* merging, stated fairly.

If you can't fill all six, you're not ready to write the code — that's the lesson, not a formality.
