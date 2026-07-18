# File Reading Order

28 files. Read in order; each entry says why it matters, what to look for, what to skip. Paths relative to repo root. Tracks: **[J]** junior — read fully; **[M]** mid — also read; **[S]** senior — skim unless flagged.

## Stage 1 — Orientation (30 min)

1. **[J]** [`package.json`](../../../package.json) — scripts are the repo's verb list. Look for: how `test` choreographs three processes (L40). Ignore: dependency versions.
2. **[J]** [`pnpm-workspace.yaml`](../../../pnpm-workspace.yaml) + [`turbo.json`](../../../turbo.json) — what's a workspace, which tasks cascade. Ignore: cache config details.
3. **[J]** [`CONTRIBUTING.md`](../../../CONTRIBUTING.md) — maintainer expectations; compare against what you find later.
4. **[J]** [`packages/shadcn/package.json`](../../../packages/shadcn/package.json) — exports map (L30-62) = public library surface; `bin` (L63); dev script env trick (L69).

## Stage 2 — CLI spine (2-3 h)

5. **[J]** [`packages/shadcn/src/index.ts`](../../../packages/shadcn/src/index.ts) — 53 lines, whole command surface. Predict what each command does before moving on.
6. **[J]** [`src/commands/add.ts`](../../../packages/shadcn/src/commands/add.ts) — the flagship command. Look for: schema-first flag parsing (L33-44), recovery-not-rejection on missing config (L157-211), dry-run family (L277-299). Skip on first pass: the monorepo/new-project branches.
7. **[J]** [`src/utils/add-components.ts`](../../../packages/shadcn/src/utils/add-components.ts) — orchestration + updater ordering (L116-155). **[S] flag:** workspace file routing (L258-347) is the subtlest logic in utils.
8. **[J]** [`src/registry/schema.ts`](../../../packages/shadcn/src/registry/schema.ts) — read *every* schema; this is the domain model. Look for: discriminated unions (L100-114, L179-191), the sync-warning comment (L3-4).
9. **[M]** [`src/registry/resolver.ts`](../../../packages/shadcn/src/registry/resolver.ts) — the hardest file. Budget an hour. Look for: `_source` tracking, visited-set recursion, Kahn's sort (L622-743). Ignore on first pass: `registryGetTheme` legacy shim (L502-576).
10. **[M]** [`src/registry/fetcher.ts`](../../../packages/shadcn/src/registry/fetcher.ts) — promise cache (L24-51), typed error mapping (L95-115).
11. **[M]** [`src/registry/builder.ts`](../../../packages/shadcn/src/registry/builder.ts) + [`env.ts`](../../../packages/shadcn/src/registry/env.ts) + [`context.ts`](../../../packages/shadcn/src/registry/context.ts) — auth trio; small files, big security surface.
12. **[J]** [`src/utils/is-safe-target.ts`](../../../packages/shadcn/src/utils/is-safe-target.ts) — read line by line; it's a security control and only 98 lines.
13. **[M]** [`src/utils/updaters/update-env-vars.ts`](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts) — the cleanest updater; learn the updater *shape* here before attempting update-files.
14. **[S]** [`src/utils/updaters/update-files.ts`](../../../packages/shadcn/src/utils/updaters/update-files.ts) — 1,130 lines. Skim structure: resolveFilePath, overwrite prompting, transformer invocation. Read fully only when a ticket touches it.
15. **[M]** [`src/utils/transformers/index.ts`](../../../packages/shadcn/src/utils/transformers/index.ts) — pipeline harness (72 lines). Then **one** transformer with its test, e.g. [`transform-aschild.ts`](../../../packages/shadcn/src/utils/transformers/transform-aschild.ts) + its `.test.ts` — the test file teaches the transform's contract faster than the implementation.
16. **[M]** [`src/utils/get-project-info.ts`](../../../packages/shadcn/src/utils/get-project-info.ts) — framework sniffing via config-file globs (L46-104). Ask: what happens for a framework it doesn't know?
17. **[S]** [`src/commands/init.ts`](../../../packages/shadcn/src/commands/init.ts) — 1,017 lines; skim for the backup/restore imports (L28-33) and option schema (L67-97).

## Stage 3 — Registry production side (1-2 h)

18. **[M]** [`apps/v4/scripts/build-registry.mts`](../../../apps/v4/scripts/build-registry.mts) — read the doc comment (L26-58) fully, skim the rest for the constants (L60-105).
19. **[J]** [`apps/v4/registry/new-york-v4/ui/button.tsx`](../../../apps/v4/registry/new-york-v4/ui/button.tsx) — the canonical component: cva + Slot + data-attrs.
20. **[M]** [`packages/shadcn/src/commands/build.ts`](../../../packages/shadcn/src/commands/build.ts) — publisher-side of the contract; 100 lines.
21. **[M]** [`apps/v4/lib/registry.ts`](../../../apps/v4/lib/registry.ts) — site-side lookup, LRU + negative caching, the regex `fixImport` counter-example (L252-286).
22. **[S]** [`apps/v4/lib/blocks.ts`](../../../apps/v4/lib/blocks.ts) — note the `"use server"` directive on L1 and ask whether these are actually invoked as server actions or just server-only helpers (investigate).

## Stage 4 — Site UI (1 h)

23. **[J]** [`apps/v4/app/(app)/docs/[[...slug]]/page.tsx`](../../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx) — static generation trio (L16-22), metadata, fumadocs source.
24. **[J]** [`apps/v4/components/component-preview.tsx`](../../../apps/v4/components/component-preview.tsx) → [`component-preview-tabs.tsx`](../../../apps/v4/components/component-preview-tabs.tsx) — the server/client boundary pair. Look for: what crosses as props.
25. **[S]** [`apps/v4/app/api/search/route.ts`](../../../apps/v4/app/api/search/route.ts) — 5 lines; the lesson is *that* it's 5 lines (framework-delegated search).

## Stage 5 — Tests and CI (1 h)

26. **[J]** [`packages/tests/src/utils/helpers.ts`](../../../packages/tests/src/utils/helpers.ts) — how tests run the real binary; every seam is visible here.
27. **[J]** [`packages/tests/src/tests/add.test.ts`](../../../packages/tests/src/tests/add.test.ts) — behavioral assertion style; note the intentional "no mocked registry" comment (L12-13).
28. **[M]** [`.github/workflows/test.yml`](../../../.github/workflows/test.yml) + [`code-check.yml`](../../../.github/workflows/code-check.yml) — what CI actually enforces. Compare with what `pnpm check` runs ([package.json:35](../../../package.json#L35)).

## Track summaries

- **Junior path (files 1-8, 12-13, 19, 23-24, 26-27):** goal = locate and explain; you can answer "where does X happen?"
- **Mid path (+9-11, 15-16, 18, 20-21, 28):** goal = modify safely; you can answer "what breaks if I change X?"
- **Senior path (+14, 17, 22, 25 + the flagged sections):** goal = critique; you can answer "what would I redesign, and what's the migration?"

Pause-and-predict discipline: before opening each file, write one sentence guessing its job from its name. Score yourself at the end — under 60% right means you're reading too fast to build a model.
