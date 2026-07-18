# Senior Build Projects

Six projects, 2 days to 4 weeks. Each is realistic — something a maintainer might actually accept — with full design/migration/test/rollout thinking. These are portfolio pieces and system-design stories at once.

---

## Project 1: Lifecycle-safe registry session (2 weeks)

Problem: module-level header context ([context.ts](../../../packages/shadcn/src/registry/context.ts)) and fetch cache ([fetcher.ts:24](../../../packages/shadcn/src/registry/fetcher.ts#L24)) were built for one-shot CLI runs; the long-lived MCP server ([mcp/index.ts](../../../packages/shadcn/src/mcp/index.ts)) shares them across concurrent tool calls.
Product value: eliminates a class of cross-tenant token/data leakage as MCP usage grows.
Design checklist: session object owning headers + cache; created per command and per MCP request; module functions become shims for one minor version; cache gains eviction-on-rejection and optional TTL.
Architecture decisions: pass session explicitly vs AsyncLocalStorage (recommend the former for testability; ALS if too many call sites); where the session boundary sits.
Likely files: `registry/context.ts`, `fetcher.ts`, `resolver.ts` (threads session), `mcp/index.ts`, `commands/*` entrypoints.
Migration plan: (1) introduce session + shims, (2) route CLI commands, (3) route MCP, (4) deprecate shims. Each step independently shippable.
Test plan: failing concurrency test first (two sessions, interleaved, no cross-talk); rejection-eviction test; full existing suite unchanged.
Security plan: assert per-URL scoping preserved; add a test that a `@a` token never appears on a `@b` request.
Performance plan: per-request cache means less cross-request reuse in MCP — measure; add short TTL if it regresses.
Rollout/rollback: shims allow gradual; revert = delete new call sites.
Open questions: does any current behavior *rely* on cross-command cache persistence? Stretch: request coalescing across concurrent MCP calls.
Interview story: "Refactored shared mutable state into per-operation sessions after proving a concurrency hazard with a test."

## Project 2: zod-driven schema pipeline (1 week)

Problem: registry-item shape lives in zod *and* a hand-synced JSON Schema ([schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4)).
Product value: kills silent drift that breaks third-party authoring tools.
Design checklist: generate JSON Schema from zod at build; CI drift check; single-source docs generation as a stretch.
Migration: generate alongside → diff-verify against committed → delete hand copy after one release.
Test plan: snapshot generated schema; CI fails on uncommitted drift; validate a corpus of real registry items against both old and new to prove equivalence before switch.
Rollout/rollback: keep both one release; feature-flag the CI check.
Open questions: editor-tooling depends on the exact JSON Schema URL/shape — verify no consumer breaks.
Interview story: "Eliminated a schema duplication by generating from a single source with a drift guard."

## Project 3: Transactional `add` with staging + resume (3-4 weeks)

Problem: `add` has no atomicity ([03/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)); a crash mid-install leaves partial state.
Product value: safe installs on flaky machines; foundation for a real `undo`.
Design checklist: stage file writes to a temp dir, fsync, atomic-move per file; a journal enabling resume; what *can't* be staged (package-manager installs — must be ordered/idempotent around the staging).
Architecture decisions: journal format; where the commit point is; interaction with existing overwrite prompts and receipts.
Likely files: `utils/updaters/update-files.ts`, a new `transaction.ts`, `add-components.ts` orchestration.
Migration: opt-in `--atomic` first; measure; consider default later.
Test plan: inject a crash between updaters (fault-injection helper); assert either full apply or clean rollback; idempotent resume.
Security/perf: staging doubles transient disk; fsync cost. Rollback: flag-gated.
Open questions: is the partial-install frequency high enough to justify this? (Measure via issue triage first — a senior might *recommend not building it* and say why. That recommendation is itself a strong answer.)
Interview story: "Designed staged, resumable installs — and scoped it opt-in after weighing the partial-failure frequency."

## Project 4: Registry authoring linter (`shadcn lint-registry`) (2 weeks)

Problem: registry authors discover mistakes only when *consumers* fail to install ([03/02](../03-architecture-and-patterns/02-data-model-and-persistence.md) — referential integrity is checked at read).
Product value: shift-left validation for the third-party ecosystem.
Design checklist: a command that resolves every item locally, checks dangling `registryDependencies`, cyclic deps (reuse the resolver's detection), unsafe targets, missing content, unresolved env vars; reuses `resolveRegistryTree` and `isSafeTarget`.
Likely files: new `commands/lint-registry.ts`, reuse of `registry/*` and `utils/is-safe-target.ts`.
Migration: net-new command, additive.
Test plan: fixture registries with each defect class; assert each is reported with actionable output.
Rollout: ship behind docs; encourage in CI examples.
Open questions: overlap with existing `validate-registries.mts` (site-internal) — unify or keep separate? Stretch: `--fix` for mechanical issues.
Interview story: "Built a shift-left linter for a decentralized ecosystem, reusing the resolver's own graph logic."

## Project 5: Concurrent, level-batched dependency resolution (2 weeks)

Problem: resolution recurses level-by-level ([resolver.ts:366-473](../../../packages/shadcn/src/registry/resolver.ts#L366-L473)); deep graphs = many sequential rounds.
Product value: faster `add` for blocks with deep trees; better MCP latency.
Design checklist: **measure first** ([05/04](../05-quality-engineering/04-performance-thinking.md)) — confirm resolution is a real cost vs install; then batch fetches per BFS level with the existing promise cache; preserve topo-sort correctness and cycle handling.
Test plan: correctness parity against current resolver over the full resolver.test.ts corpus; a perf test on a synthetic deep graph.
Risk: reordering could disturb the deepmerge order invariant ([resolver.ts:304-330](../../../packages/shadcn/src/registry/resolver.ts#L304-L330)) — the parity suite is the guard. Rollback: keep behind comparison until parity proven.
Open questions: is the win worth the complexity if install dominates? (Possibly not — and saying so is fine.)
Interview story: "Sped up dependency resolution with level-batched fetches while proving correctness parity against the existing test corpus."

## Project 6: Private registry reference implementation + auth guide (2-3 weeks)

Problem: the client supports private registries with auth ([builder.ts](../../../packages/shadcn/src/registry/builder.ts)), but there's no reference server showing the contract from the *other* side.
Product value: unblocks companies self-hosting internal component registries.
Design checklist: a minimal server emitting schema-valid items with token auth honoring the client's per-URL header expectations; CI-runnable; a security guide (token rotation, scoping, CORS-not-applicable, RFC 7807 errors the client parses — [fetcher.ts:70-92](../../../packages/shadcn/src/registry/fetcher.ts#L70-L92)).
Test plan: run the real CLI against it in integration (mirrors [packages/tests/src/utils/registry.ts](../../../packages/tests/src/utils/registry.ts)).
Rollout: docs + example repo. Open questions: hosting guidance scope.
Interview story: "Wrote the reference server + security guide for private registries, validating the client's auth contract end to end."

---

## How to run a build project

Start with the **design checklist as a written doc** ([07/02 RFC template](../07-career-and-collaboration/02-writing-prs-and-rfcs.md)). Get the measure-first steps done before committing to the expensive ones (Projects 3 and 5 explicitly might end in "don't build it" — that's a senior outcome, not a failure). Land the test that proves the problem before the code that fixes it. Each project maps to one strong STAR story ([08/06](../08-interview-prep/06-behavioral-star-stories.md)).
