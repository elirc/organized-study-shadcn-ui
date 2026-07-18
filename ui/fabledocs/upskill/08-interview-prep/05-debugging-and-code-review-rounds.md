# Debugging and Code-Review Rounds

Timed simulations. Set a real timer. The interviewer follow-ups are written to push you one level up; answer them aloud. Grading rubrics at the end of each.

---

## Debugging Round 1 (15 min): "401 despite a valid token"

Setup given to you: `shadcn add @acme/x` returns 401; the token works in curl. (Full scenario: [05/03 Scenario 1](../05-quality-engineering/03-systematic-debugging.md#scenario-1-shadcn-add-acmenavbar-returns-401-but-my-token-works-in-curl).)
Your narration must hit: classify by error *type* (typed error means request went out) → check the var is set → check the CLI loads it (`.env` from cwd, [add.ts:71](../../../packages/shadcn/src/commands/add.ts#L71)) → trace expansion to the silent-drop ([builder.ts:120-140](../../../packages/shadcn/src/registry/builder.ts#L120-L140)).
Interviewer follow-ups: "How would you confirm the header is dropped without a debugger?" (log before [fetcher.ts:62](../../../packages/shadcn/src/registry/fetcher.ts#L62), or unit-test `buildHeadersFromRegistryConfig`). "How do you prevent this class of bug?" (warn on unresolved vars — Ticket 1; loud vs silent defaults).
Rubric — Basic: guesses "token expired." Solid: walks the value backward hop by hop. Strong: names the silent-empty-expansion root cause *and* proposes the observability fix, distinguishing this from a server-side 401.

## Debugging Round 2 (15 min): "Green locally, red in CI"

Setup: `add.test.ts` times out in CI only. (Scenario: [05/03 Scenario 4](../05-quality-engineering/03-systematic-debugging.md#scenario-4-ci-is-red-on-pnpm-test-but-everything-passes-locally).)
Narration: timeout ⇒ suspect an unguarded prompt (CI can't answer) → diff for new `prompts(` without flag guards → else registry-artifact staleness (CI builds fresh) → else version skew.
Follow-ups: "Why does a prompt hang CI but not your machine?" (`CI=true` + no stdin; [helpers.ts:44-46](../../../packages/tests/src/utils/helpers.ts#L44-L46)). "How do you reproduce locally?" (`CI=true`, cold artifacts).
Rubric — Strong: enumerates the *state CI doesn't share* (warm server, built artifacts, env, versions) before touching code, and identifies the prompt-guard regression as the likeliest cause from the symptom alone.

## Debugging Round 3 (15 min): "My fix works but I still see the bug"

Setup: you fixed a demo lookup but the docs page still shows "not found." (Scenario: [05/03 Scenario 3](../05-quality-engineering/03-systematic-debugging.md#scenario-3-docs-page-shows-component-not-found-for-a-demo-that-exists-on-disk).)
Narration: is the demo in the generated index? (rerun `registry:build`) → is the negative LRU cache serving a stale `null`? ([lib/registry.ts:136-138](../../../apps/v4/lib/registry.ts#L136-L138), 5-min TTL) → restart dev server.
Follow-ups: "Why would a correct fix still show the failure?" (generated-artifact staleness + negative caching compound). "How would you make the next person's debug faster?" (better fallback message — Ticket 13).
Rubric — Strong: articulates "is my observation current?" as a first-class debugging question and names both staleness sources.

---

## Code-Review Round 1 (10 min): "Parallelize the updaters"

Present the diff from [04/04 Kata 1](../04-code-reading-gym/04-review-katas.md#kata-1-speed-up-add-by-parallelizing-updaters). You have 10 minutes to review aloud.
Must produce: blocking finding (breaks CSS-last + deps-first ordering, [add-components.ts:142-155](../../../packages/shadcn/src/utils/add-components.ts#L142-L155)); important finding (no measurement; install likely dominates); a kind blocking comment.
Follow-ups: "The author says tests pass." (ordering/watcher behavior isn't asserted — passing tests don't prove it's safe). "What would make you approve it?" (a profile showing a real win + only the genuinely-independent updaters parallelized).
Rubric — Strong: correct severity, demands evidence, proposes the safe subset.

## Code-Review Round 2 (10 min): "Replace Kahn's with DFS"

Diff from [04/04 Kata 6](../04-code-reading-gym/04-review-katas.md#kata-6-refactor-replace-kahns-algorithm-with-recursive-dfs).
Must produce: blocking (cycle behavior changed; "tests pass" means the cycle case is uncovered — verify in resolver.test.ts before believing it); the refactor PR must *add* the missing test.
Follow-ups: "It's 40 fewer lines." (line count is not a virtue in load-bearing graph code). "How do you verify behavior preservation?" (parity suite over the full corpus + an explicit cycle test).
Rubric — Strong: refuses to bless a behavior-preserving refactor that can't enumerate the behaviors, especially the ugly cycle-fallback one.

## Code-Review Round 3 (10 min): "Add telemetry"

Diff from [04/04 Kata 5](../04-code-reading-gym/04-review-katas.md#kata-5-add-telemetry-to-the-cli).
Must produce: blocking on privacy (`cwd` leaks PII-adjacent data; no opt-out) *even though the code works*; important on fire-and-forget delaying exit.
Follow-ups: "But it's anonymous." (cwd/project names aren't; consent is still required). "How should telemetry be done?" (opt-out env + loud first-run notice + docs; it's a product decision, not a PR).
Rubric — Strong: treats privacy as blocking, separates "works" from "acceptable," and routes it to an RFC.

---

## How to practice these

Record yourself. Debugging rounds are graded on *method visible in your narration* (differential diagnosis, cheapest-probe-first, "is my observation current?"), not on reaching the answer fast. Review rounds are graded on *finding the real issue, rating severity correctly, and phrasing it so the author fixes it without feeling attacked*. Both are learnable by reps; do one per day in your cram week ([07](07-two-week-cram-plan.md)).
