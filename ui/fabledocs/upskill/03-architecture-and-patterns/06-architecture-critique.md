# Architecture Critique

The senior exercise: praise precisely, criticize constructively, and cost every recommendation. Confirmed observations are anchored; hypotheses are labeled. This file doubles as system-design interview prep — pair it with [08/04](../08-interview-prep/04-system-design-from-this-repo.md).

## Strongest design choices (defend these in an interview)

1. **Static registry, versioned media type in reserve.** Zero-marginal-cost reads, CDN availability, and the `application/vnd.shadcn.v1+json` Accept header ([fetcher.ts:54](../../../packages/shadcn/src/registry/fetcher.ts#L54)) keeps an evolution path open. Confidence: confirmed.
2. **One schema, exported, re-validated at every boundary.** [`shadcn/schema`](../../../packages/shadcn/package.json#L39-L42) consumed by the site, third-party tooling, and the CLI itself; parse at network, disk, and module seams ([resolver.ts:346-357](../../../packages/shadcn/src/registry/resolver.ts#L346-L357)). This is what lets a decentralized ecosystem exist. Confirmed.
3. **The env-var seam (`REGISTRY_URL`).** Dev, tests, and self-hosting all ride one substitution point ([constants.ts:4-5](../../../packages/shadcn/src/registry/constants.ts#L4-L5)). Textbook dependency inversion at the *configuration* level. Confirmed.
4. **Test budget allocation.** 2,403 unit-test lines on the resolver (pure logic), real-binary integration tests for I/O orchestration ([packages/tests](../../../packages/tests)), ~nothing on UI. Risk-weighted, not coverage-weighted. Confirmed by file sizes; the *wisdom* of it is judgment — defend it.
5. **Consent UX for destructive operations.** dry-run/diff/view ([add.ts:277-299](../../../packages/shadcn/src/commands/add.ts#L277-L299)), overwrite prompts, theme-overwrite confirmation ([add.ts:112-134](../../../packages/shadcn/src/commands/add.ts#L112-L134)), receipts after every run. Confirmed.
6. **Shared transform implementation between CLI and build pipeline** ([build-registry.mts:10-16](../../../apps/v4/scripts/build-registry.mts#L10-L16) imports from `shadcn/utils`): the styled output users install and the previews they browse can't drift apart. Confirmed.

## Risks and tradeoffs (ranked; full table in [risk register](../09-reference/risk-register.md))

1. **Schema duplication** — zod source vs hand-synced JSON Schema ([schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4)). Drift breaks third-party authoring silently. *Confirmed duplication; drift is hypothesis.*
2. **Module-level mutable state under a long-lived consumer** — registry context ([context.ts:5-14](../../../packages/shadcn/src/registry/context.ts#L5-L14)) and promise cache ([fetcher.ts:24](../../../packages/shadcn/src/registry/fetcher.ts#L24)) were designed for one-shot CLI runs; the MCP server changes the lifetime assumptions. *Confirmed structure; interleaving bug is hypothesis (needs a concurrency test to confirm).*
3. **No atomicity in `add`** — partial installs on crash; recovery = re-run. *Confirmed absence; severity depends on crash frequency (unknown).*
4. **Comment/code contradiction on builtin override** ([constants.ts:42](../../../packages/shadcn/src/registry/constants.ts#L42) vs [builder.ts:36](../../../packages/shadcn/src/registry/builder.ts#L36)) — security-adjacent ambiguity: a project's committed `components.json` can silently redirect `@shadcn` fetches. *Confirmed contradiction; intent unknown — investigate.*
5. **v0 special-casing across three layers** ([add.ts:256-258](../../../packages/shadcn/src/commands/add.ts#L256-L258), [add-components.ts:62-63](../../../packages/shadcn/src/utils/add-components.ts#L62-L63), [builder.ts:151-158](../../../packages/shadcn/src/registry/builder.ts#L151-L158)) — partner coupling smeared across the cake. Confirmed.
6. **Silent degradation points** — swallowed dependency-fetch errors ([resolver.ts:464-467](../../../packages/shadcn/src/registry/resolver.ts#L464-L467)), skip-invalid-item builds ([build.ts:72-80](../../../packages/shadcn/src/commands/build.ts#L72-L80)), empty env expansion ([env.ts:2](../../../packages/shadcn/src/registry/env.ts#L2)). Individually defensible; *as a set*, the system's failure posture leans quiet. Confirmed individually.
7. **Three runtimes (Node/Bun/browser) + three package managers tested** — contributor surface tax. Confirmed ([test.yml:19-46](../../../.github/workflows/test.yml#L19-L46)).

## Prioritized improvements (each with migration path + test strategy)

**P1 — Generate the JSON Schema from zod.** Mechanism: `zod-to-json-schema` is *already a dependency* ([packages/shadcn/package.json:116](../../../packages/shadcn/package.json#L116), used by MCP). Migration: build step emits `registry-item.json`; CI diff-check against committed copy; delete hand-edited file after one release. Test: snapshot the generated schema; fail CI on uncommitted drift. Blast radius: tooling-only. This is the highest leverage/lowest risk change in the repo.

**P2 — Make fetch-layer state lifecycle-safe.** Migration: wrap context+cache in a `RegistrySession` object; CLI creates one per command (behavior identical); MCP creates one per tool call. Keep module-level functions as deprecated shims delegating to a default session for one minor version. Test: a concurrency unit test interleaving two sessions with different headers, asserting no cross-talk; a rejected-fetch-then-retry test for cache eviction. Rollback: shims mean reverting is deleting the new call sites.

**P3 — Loud-mode for silent degradations.** Add a `--strict` flag (or default-on warnings): unresolved env var names ([extractEnvVars](../../../packages/shadcn/src/registry/env.ts#L5-L15) exists, unused for this), swallowed dependency errors logged at debug, build summarizing skipped items with nonzero exit under `--strict`. Test: golden-output tests per warning. UX risk: noise — mitigate with dedup-per-run.

**P4 — Extract the v0 adapter.** One module owning URL detection/rewriting/app-index policy; three call sites delegate. Test: existing integration tests cover behavior; add unit tests on the adapter. Cheap, pure deletion of duplication.

**P5 — Timeouts on registry fetches.** AbortController + ~30s default, configurable. Matters mostly for MCP. Test: msw-delayed response.

## What I'd change owning this for 3 months

Month 1: P1 + P4 (trust-building, zero-risk). Month 2: P2 with the concurrency test landing *first* (prove the hazard, then fix it — the test doubles as the justification PR reviewers need). Month 3: P3 + P5, plus an ADR (architecture decision record) documenting the builtin-override intent (risk #4) after asking maintainers — because the cheapest fix for ambiguity is a paragraph, not code.

What I would *not* do: add a database, rewrite updaters as a transaction engine, or centralize third-party registry validation. Each fights the architecture's core bet (decentralized, static, user-owned) for marginal gain. Being able to list the changes you'd *refuse* is the strongest senior signal in this whole file.

Drill: pick P2 and write the RFC one-pager ([07/02 template](../07-career-and-collaboration/02-writing-prs-and-rfcs.md)) — problem, evidence anchors, design, migration, test plan, rollback. Self-grade against the migration/test/rollback completeness above.
