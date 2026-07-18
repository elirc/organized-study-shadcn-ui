# Testing Strategy

## The layers this repo actually has

| Layer | Lives | Runs | Covers | Doesn't cover |
| --- | --- | --- | --- | --- |
| Unit (colocated `*.test.ts`) | next to source in `packages/shadcn/src/**` | `pnpm shadcn:test` (inferred) | pure logic: resolver graph math, builders, parsers, transformers, updater merge policies | process orchestration, real network, disk layout |
| Integration (black-box) | [`packages/tests/src/tests`](../../../packages/tests/src/tests) | `pnpm test` (registry build + live server + vitest) | the shipped binary end to end: init/add/apply/search/view/registries against fixture projects | unit-level edge cases (too slow to enumerate here) |
| Registry validation | [`validate-registries.mts`](../../../apps/v4/scripts/validate-registries.mts) + [CI workflow](../../../.github/workflows/validate-registries.yml) | CI | published artifacts conform to schema | semantic correctness of components |
| Visual/UI | — | — | **nothing automated**; capture scripts ([capture-registry.mts](../../../apps/v4/scripts/capture-registry.mts)) produce screenshots for humans | regressions in rendering |

Where the budget went, by evidence: [resolver.test.ts](../../../packages/shadcn/src/registry/resolver.test.ts) 2,403 lines vs resolver 743; [update-fonts.test.ts](../../../packages/shadcn/src/utils/updaters/update-fonts.test.ts) 1,602 lines; [api.test.ts](../../../packages/shadcn/src/registry/api.test.ts) 1,811. Test mass concentrates on **pure logic with many input shapes** — exactly where unit tests have the best cost/coverage ratio.

## What belongs at each layer (the transferable rule)

Put a test at the *lowest* layer that can observe the failure: graph-ordering bug → unit (no server needed); alias-rewrite-in-real-project bug → integration (needs tsconfig + fs layout); "published button.json is valid" → artifact validation. Anti-pattern to name in interviews: testing resolver logic through the CLI binary — 100× slower, same information.

## What deliberately isn't tested

- UI rendering: acceptable because the *site* is the product's brochure; the *components* are exercised by every preview during authoring. Disagree? Good — argue it in [08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md).
- Prompts/interactivity: sidestepped via `CI=true` + flags ([helpers.ts:44-46](../../../packages/tests/src/utils/helpers.ts#L44-L46)); prompt *content* is untested. The tripwire is the 60s timeout.
- Real production registry: integration tests hit the *local* registry, though the suite header says some tests intentionally run against real fetch paths ([add.test.ts:12-13](../../../packages/tests/src/tests/add.test.ts#L12-L13) — read the note).

## Isolation, fixtures, and flake prevention

- **Isolation**: every test copies its fixture to `test-{pid}-{uuid8}-{name}` ([helpers.ts:18-28](../../../packages/tests/src/utils/helpers.ts#L18-L28)) — parallel-safe, no shared mutable project.
- **Fixtures as minimal apps**: [`packages/tests/fixtures/`](../../../packages/tests/fixtures) (next-app, vite-app, remix-app, no-framework, monorepo-imports…) — each encodes one project *shape*, not one test case. Adding a shape = new fixture; adding a case = new temp copy.
- **Mock registry when needed**: [`utils/registry.ts`](../../../packages/tests/src/utils/registry.ts) can stand up a local registry server for hostile/synthetic payloads; msw ships in the CLI package for unit-level HTTP mocking ([packages/shadcn/package.json:102](../../../packages/shadcn/package.json#L102)).
- **Time/randomness**: barely used (uuid for dir names only) — notice how much flake risk simply *doesn't exist* because the system has no clocks, no DB, no shared server state. Architecture is the first flake-prevention tool.
- **Determinism watch-item**: Map-iteration order feeding the topo sort — if a flake ever appears in resolution order, that's the first suspect ([Scenario 5](03-systematic-debugging.md)).

## The choreography (worth memorizing)

`pnpm test` = `registry:build` → `start-server-and-test v4:dev :4000 test:dev` ([package.json:39-42](../../../package.json#L39-L42)). Implication chain: integration tests require the registry artifacts to be fresh and the CLI built — most "my test fails weirdly" reports in a repo like this are **stale artifact** problems, not logic problems.

## Drills

1. For each bug below, name the cheapest layer that catches it: (a) topo sort drops an item on cycles; (b) `--overwrite` ignored in monorepos; (c) published `card.json` missing a file's content; (d) new prompt hangs CI. (Answers: unit / integration / validation / integration-by-timeout.)
2. Read one describe-block of [resolver.test.ts](../../../packages/shadcn/src/registry/resolver.test.ts) and one test of [add.test.ts](../../../packages/tests/src/tests/add.test.ts); write one sentence on how assertion *style* differs (shape assertions vs filesystem facts).

Interview angle: "Describe your testing strategy" — answer with the layered-budget story and *why* (cost per failure class), not a pyramid platitude. This repo gives you numbers to cite.
