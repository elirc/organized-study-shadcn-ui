# Good First Tickets

Sixteen junior-sized tickets, spread across CLI, registry, site, tests, and docs. Each is realistic — something a maintainer could plausibly accept — and each answers the five contribution-realism questions (useful? small blast radius? follows an existing pattern? tested how? why might it be rejected?). Do the design-note thinking *before* typing.

> Practice mode: you can complete every ticket in a local clone without ever opening a PR upstream. The learning is identical; the STAR story just says "in a production open-source codebase" instead of "merged upstream."

---

## Ticket 1: Warn when a registry header's env var is unset

Difficulty: Easy — 2-4h. Skills: env handling, CLI UX.
Story: As a CLI user with a misconfigured token, I want a warning naming the missing env var instead of a bare 401.
Why good: converts the repo's most confusing auth failure (silent header drop) into a self-explanatory message; pure additive logging.
Acceptance criteria:
- [ ] When a header value contains `${VAR}` and `VAR` is unset, log a warning naming `VAR` and the registry.
- [ ] No warning when the var is set. `--silent` suppresses it.
Read first: [`builder.ts#L78-L96, L120-L140`](../../../packages/shadcn/src/registry/builder.ts#L78-L96) (where headers are dropped), [`env.ts#L5-L15`](../../../packages/shadcn/src/registry/env.ts#L5-L15) (`extractEnvVars` already exists).
Files likely touched: `packages/shadcn/src/registry/builder.ts`, `builder.test.ts`.
Plan: 1) in `buildHeadersFromRegistryConfig`, collect vars via `extractEnvVars` that expanded empty; 2) surface via `logger.warn`; 3) unit tests: unset var warns, set var silent.
What could go wrong: warning on intentionally-empty vars; noisy repeats per URL (dedupe per run).
Checks: `pnpm shadcn:test` (inferred). Review questions: should this be an error under `--yes` in CI?
Interview story potential: "I turned a silent auth failure into an actionable warning in a CLI used by millions of installs."

## Ticket 2: Fix the comment/code mismatch on built-in registry overriding

Difficulty: Easy (investigation), Medium (if behavior change) — 2-6h. Skills: reading order-of-spread semantics, maintainer communication.
Story: As a contributor, I want the code and comment at odds to be reconciled: [constants.ts:42](../../../packages/shadcn/src/registry/constants.ts#L42) says builtins "cannot be overridden," but [builder.ts:36](../../../packages/shadcn/src/registry/builder.ts#L36) and [api.ts:153-159](../../../packages/shadcn/src/registry/api.ts#L153-L159) spread user config *after* builtins.
Why good: tiny diff either way; forces the "which is intended?" conversation — ideal first-issue etiquette practice.
Acceptance criteria:
- [ ] An issue/design note stating both readings with anchors; then either fix the comment or guard the merge, per maintainer feedback.
- [ ] A test pinning the chosen behavior (`@shadcn` in user config: honored or ignored).
Read first: both anchors above; [`config.test.ts`](../../../packages/shadcn/src/registry/config.test.ts) for the test home.
What could go wrong: overriding `@shadcn` may be a *feature* (self-hosted mirrors) — do not "fix" without asking. That instinct check is the whole lesson.
Interview story potential: "I found a spec-vs-implementation contradiction in a security-adjacent path and drove it to a pinned, tested decision."

## Ticket 3: Evict rejected promises from the registry fetch cache

Difficulty: Medium — 3-5h. Skills: async caching, failure semantics.
Story: As an MCP-server user, I want a transient network failure to be retryable instead of poisoning the URL for the process lifetime.
Read first: [`fetcher.ts#L24-L51, L121-L124`](../../../packages/shadcn/src/registry/fetcher.ts#L24-L51).
Plan: attach `.catch(() => registryCache.delete(url))` when caching (careful: delete only if the cached entry is *this* promise); add a unit test with a failing-then-succeeding mock (msw is already a dependency — [package.json:102](../../../packages/shadcn/package.json#L102)).
What could go wrong: retry storms if callers loop; keep semantics "next call retries," nothing more.
Review questions: should rejection eviction apply to 404s (deterministic) or only network errors? Defend either.
Interview story potential: "I fixed a cached-rejection bug — the classic promise-cache failure mode — with a regression test."

## Ticket 4: `add --all` should skip deprecated components on Tailwind v3 too

Difficulty: Easy-Medium — 2-4h. Skills: reading gate conditions.
Story: The deprecation gate at [add.ts:141-155](../../../packages/shadcn/src/commands/add.ts#L141-L155) only runs when `tailwindVersion === "v4"`. Investigate whether v3 users adding `toast` should also be warned (not blocked), and align prompt filtering ([add.ts:346-353](../../../packages/shadcn/src/commands/add.ts#L346-L353)) with the gate.
Why good: small, behavioral, forces you to articulate *intent* from code alone.
Acceptance: documented decision + test in [`packages/tests/src/tests/add.test.ts`](../../../packages/tests/src/tests/add.test.ts).
Rejection risk: v3 may still legitimately need `toast` (sonner support matrix) — check docs before proposing.
Interview story potential: "I traced an inconsistent feature gate and shipped the aligned behavior with an integration test."

## Ticket 5: Add a `--json` output mode to `shadcn search`

Difficulty: Medium — 4-8h. Skills: CLI design, backward compatibility.
Story: As a script author, I want machine-readable search output.
Read first: [`commands/search.ts`](../../../packages/shadcn/src/commands/search.ts), [`registry/search.ts#L8-L62`](../../../packages/shadcn/src/registry/search.ts#L8-L62) (the data is already `searchResultsSchema`-shaped — you're only changing the printer).
Plan: `--json` flag → `console.log(JSON.stringify(results))`; keep human output default; integration test asserting parseable stdout.
What could go wrong: spinners/log lines contaminating stdout — send decoration to stderr or suppress with the existing `silent` machinery.
Interview story potential: "I added machine-readable output to a CLI, handling the stdout-purity problem."

## Ticket 6: Registry item file with empty `content` is silently skipped — log it

Difficulty: Easy — 1-3h. Skills: defensive coding, logging.
Story: [`update-files.ts#L107-L111`](../../../packages/shadcn/src/utils/updaters/update-files.ts#L107-L111) `continue`s when `file.content` is falsy; a registry author shipping a broken item gets no signal.
Acceptance: debug-level notice naming the file path; no behavior change otherwise; unit test.
Rejection risk: maintainers may prefer full silence for intentionally content-less entries — search fixtures for legitimate cases first.
Interview story potential: "Made a silent data-quality failure observable."

## Ticket 7: Document `SHADCN_TEMPLATE_DIR` and `REGISTRY_URL` dev seams

Difficulty: Easy — 2h. Skills: technical writing, env plumbing.
Story: As a new contributor, I want the two env vars that redirect the CLI to local resources documented in [CONTRIBUTING.md](../../../CONTRIBUTING.md).
Read first: [`packages/shadcn/package.json#L69`](../../../packages/shadcn/package.json#L69), [`helpers.ts#L82-L89`](../../../packages/tests/src/utils/helpers.ts#L82-L89), [`constants.ts#L4-L5`](../../../packages/shadcn/src/registry/constants.ts#L4-L5).
Acceptance: a "Testing against a local registry" section with the exact commands. Docs-only, zero blast radius.
Interview story potential: weak alone, but pairs with any other ticket as "I improved onboarding docs while doing X."

## Ticket 8: Add a test for `parseRegistryAndItemFromString` edge cases

Difficulty: Easy — 2-3h. Skills: test writing, regex reading.
Story: [`parser.ts#L2-L24`](../../../packages/shadcn/src/registry/parser.ts#L2-L24) has cases worth pinning: `@a/b/c` (nested item paths), `@-bad/x` (invalid namespace), bare `@`, unicode names.
Read first: [`parser.test.ts`](../../../packages/shadcn/src/registry/parser.test.ts) (252 lines — find what's *not* covered).
Acceptance: 4+ new cases; if you find a surprising behavior, report it, don't fix it in the same PR.
Interview story potential: "I hardened the grammar tests around a parsing boundary and found/pinned an edge case."

## Ticket 9: `cssHasProperties` test helper fails on multi-line CSS values — investigate

Difficulty: Medium — 3-5h. Skills: regex, test infrastructure.
Story: [`helpers.ts#L98-L115`](../../../packages/tests/src/utils/helpers.ts#L98-L115) matches `selector { ... }` with a regex that stops at the first `}` — nested blocks (media queries) and values containing `}` in strings break it. Verify with a failing case; improve or document limits.
Acceptance: a test demonstrating the limitation; either a fix (proper CSS parse via postcss, already a dependency) or a documented constraint.
Rejection risk: "good enough for our fixtures" is a legitimate maintainer response; your PR should make the cheap case for postcss.
Interview story potential: "I found my test helper could pass wrongly, and fixed the helper before it hid a real bug."

## Ticket 10: Dedupe repeated `docs` strings in resolved trees

Difficulty: Medium — 3-5h. Skills: data merging.
Story: [`resolver.ts#L319-L324`](../../../packages/shadcn/src/registry/resolver.ts#L319-L324) concatenates every item's `docs`; installing several items sharing a dependency with `docs` prints the same notice repeatedly (investigate first — the dedupe may already happen upstream via the visited set).
Acceptance: reproduce or falsify; if real, dedupe exact-duplicate blocks with a unit test in [`resolver.test.ts`](../../../packages/shadcn/src/registry/resolver.test.ts).
Interview story potential: "Investigated a suspected duplicate-output bug in a dependency resolver; shipped fix/falsification with tests."

## Ticket 11: `shadcn view` for a nonexistent item — audit the error path

Difficulty: Easy — 2-3h. Skills: error UX.
Story: run `view`, `search`, `docs` against a bogus item and grade each error message against the typed errors in [`errors.ts`](../../../packages/shadcn/src/registry/errors.ts). File one issue per unhelpful message; fix the worst.
Read first: [`commands/view.ts`](../../../packages/shadcn/src/commands/view.ts) (78 lines), [`fetcher.ts#L95-L115`](../../../packages/shadcn/src/registry/fetcher.ts#L95-L115).
Interview story potential: "I audited error UX across commands and standardized the worst path."

## Ticket 12: Add `hasMore`/`offset` example to MCP tool descriptions

Difficulty: Easy — 1-2h. Skills: API docs for machine consumers.
Story: agents paginate better when the tool description shows a concrete offset example; extend the description strings in [`mcp/index.ts#L43-L90`](../../../packages/shadcn/src/mcp/index.ts#L43-L90).
Why good: tool descriptions are prompt engineering — a docs change that alters runtime behavior of every connected agent; tiny diff, observable effect.
Rejection risk: description bloat; keep it to one sentence per tool.
Interview story potential: "I treated LLM tool descriptions as an API contract and improved agent pagination behavior."

## Ticket 13: Site — "Component not found" fallback should name the style searched

Difficulty: Easy — 1-2h. Skills: React server components, DX.
Story: [`component-preview.tsx#L71-L81`](../../../apps/v4/components/component-preview.tsx#L71-L81) prints the name but not `styleName`; authors debugging a new style waste time. Add the style to the message.
Acceptance: message shows both; no layout regression on any docs page using previews.
Interview story potential: small; bundle with Ticket 14.

## Ticket 14: Site — memoize `getAllBlocks` filtering

Difficulty: Medium — 3-4h. Skills: server-side perf measurement first.
Story: [`blocks.ts#L21-L72`](../../../apps/v4/lib/blocks.ts#L21-L72) rebuilds and revalidates the full map per call. **Measure first** (it's build-time/static mostly — the win may be zero). Deliver either a memo + numbers, or a comment documenting why it doesn't matter.
Why good: teaches "optimization PRs must carry measurements" — expect rejection without them.
Interview story potential: "I profiled before optimizing and shipped the honest result — including when it was 'no change needed.'"

## Ticket 15: Integration test — hostile file target is rejected

Difficulty: Medium — 4-6h. Skills: security testing, fixtures.
Story: unit tests cover [`is-safe-target.ts`](../../../packages/shadcn/src/utils/is-safe-target.ts) ([is-safe-target.test.ts](../../../packages/shadcn/src/utils/is-safe-target.test.ts)), but no end-to-end test proves `add` aborts on a registry item targeting `../../evil.ts` (verify absence first in [packages/tests/src/tests/add.test.ts](../../../packages/tests/src/tests/add.test.ts)).
Plan: add a hostile item JSON to [`packages/tests/fixtures/registry/`](../../../packages/tests/fixtures/registry), add it by local path, assert nonzero exit + file absent + error text from [add-components.ts:456-459](../../../packages/shadcn/src/utils/add-components.ts#L456-L459).
Interview story potential: strong — "I added the end-to-end regression test for the CLI's path-traversal defense."

## Ticket 16: Normalize duplicated TARGET_ALIAS_KEYS constant

Difficulty: Easy-Medium — 2-4h. Skills: safe deduplication.
Story: `TARGET_ALIAS_KEYS = ["components", "ui", "lib", "hooks"]` is defined in both [add-components.ts:258](../../../packages/shadcn/src/utils/add-components.ts#L258) and [update-files.ts:43](../../../packages/shadcn/src/utils/updaters/update-files.ts#L43). Extract to one shared location; keep types (`TargetAliasKey`) intact.
Why good: the canonical "safe refactor" — no behavior change, easy to verify by typecheck + existing tests.
Rejection risk: maintainers sometimes prefer duplication over coupling two modules; your PR description should say why the shared constant is the *same concept*, not coincidentally-equal values.
Interview story potential: "I removed a duplicated invariant so the two consumers can't drift."

---

## How to work any ticket

1. Reproduce/verify the premise (several tickets are deliberately "investigate first").
2. Write the design note: intent, blast radius, test plan, rejection risks.
3. Implement smallest diff. 4. Test at the right layer. 5. Write the PR description using [07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md). 6. Fill the STAR worksheet ([08/06](../08-interview-prep/06-behavioral-star-stories.md)) while it's fresh.
