# Behavioral STAR Stories

Ten worksheets. Source them from your actual work in [06-contribution-practice](../06-contribution-practice/README.md) — even done in a local clone, the engineering judgment is real and the story is honest if you phrase provenance accurately ("in a large open-source codebase" rather than "shipped to production" unless you did). Fill Situation/Task/Action/Result; rehearse to under 2 minutes ending on impact.

Format reminder — S: context. T: your specific responsibility. A: what *you* did (not "we"). R: outcome, quantified if possible.

---

## Story 1: Learning a complex codebase fast
Prompts: "walk me through a time you got up to speed on unfamiliar code" / "biggest codebase you've navigated."
Source: this whole curriculum / [01 cartography](../01-codebase-cartography/README.md).
S: joined/took on the shadcn/ui monorepo — CLI + Next site + shared schema, ~25k lines in the CLI alone, no docs for internals.
T: become productive enough to contribute safely in days.
A: mapped it manifests-first, traced one full flow end to end (`add button`), read the tests to learn contracts, built a public-vs-private surface list before touching anything.
R: could explain the install pipeline on a whiteboard and shipped a first change without breaking a public contract.
Senior-signal: led with *method* (entry points → one flow → tests → breadth), not "I read everything."
Resume bullet: *Ramped on a 25k-line multi-package TS monorepo by tracing its core flow and contracts; contributing safely within days.*

## Story 2: Finding a subtle bug others missed
Prompts: "a hard bug" / "something you caught that others didn't."
Source: [Ticket 3](../06-contribution-practice/01-good-first-tickets.md) — rejected-promise cache retention.
S: the registry fetch layer cached promises to dedupe requests.
T: investigate flaky auth/network failures under the long-lived MCP server.
A: identified that a *rejected* promise stayed cached ([fetcher.ts:45-51](../../../packages/shadcn/src/registry/fetcher.ts#L45-L51)), poisoning a URL for the process lifetime; wrote a failing-then-succeeding test to prove it; fixed with rejection eviction.
R: transient errors became retryable; regression test guards it.
Senior-signal: understood *why* it only mattered for the long-lived consumer — the same code is fine in the short-lived CLI.
Resume bullet: *Diagnosed and fixed a cached-rejection bug in a shared fetch layer, with a regression test.*

## Story 3: A security-minded catch
Prompts: "a time you improved security" / "caught a vulnerability."
Source: [Ticket 15 / is-safe-target](../06-contribution-practice/01-good-first-tickets.md) + [R2 risk](../09-reference/risk-register.md).
S: the CLI writes files to paths declared in untrusted registry JSON.
T: assess the path-traversal defense.
A: read [is-safe-target.ts](../../../packages/shadcn/src/utils/is-safe-target.ts) line by line, confirmed the layered defense, and flagged a residual Windows drive-letter prefix-match nuance ([79-84](../../../packages/shadcn/src/utils/is-safe-target.ts#L79-L84)); proposed an end-to-end regression test proving `add` aborts on a hostile target.
R: closed a coverage gap between unit and integration for a security control.
Senior-signal: distinguished confirmed defense from *possible* residual risk without crying wolf.
Resume bullet: *Audited a path-traversal control and added the end-to-end regression test for a code-writing CLI.*

## Story 4: A technical tradeoff you weighed
Prompts: "a decision with tradeoffs" / "when you chose between two approaches."
Source: [Kata 6 in review](../04-code-reading-gym/03-fake-code-contrasts.md#contrast-6-safely-editing-code) — AST vs regex.
S: source code needed programmatic rewriting.
T: choose the mechanism.
A: reasoned by blast radius — AST (ts-morph) for code written into strangers' projects where correctness is paramount, but recognized the site legitimately uses regex for its own display corpus where failure is cosmetic.
R: matched tool to risk instead of applying dogma.
Senior-signal: could argue *both* choices as correct in their context.
Resume bullet: *Applied AST-based transforms where correctness mattered and lighter tooling where it didn't, judged by blast radius.*

## Story 5: Disagreeing with someone (respectfully)
Prompts: "a disagreement with a colleague."
Source: [07/03 respectful-disagreement script](../07-career-and-collaboration/03-maintainer-communication.md).
S: reviewer wanted to keep a duplicated constant; I thought it was one invariant ([Kata 4](../06-contribution-practice/04-refactor-and-design-katas.md)).
T: make my case without derailing the PR.
A: stated my reasoning (same invariant → drift is a real bug), offered the alternative (cross-referencing comment), and explicitly yielded the decision to the code owner.
R: aligned on a solution; relationship intact.
Senior-signal: separated *my reasoning* from *the decision*, which wasn't mine to make.
Resume bullet: *Navigated a review disagreement by stating reasoning and deferring the call to the owner.*

## Story 6: Handling ambiguity
Prompts: "an ambiguous problem" / "incomplete requirements."
Source: [Ticket 2](../06-contribution-practice/01-good-first-tickets.md) — comment/code contradiction on builtin override.
S: a code comment said builtins "cannot be overridden," but the code spread user config over them ([constants.ts:42](../../../packages/shadcn/src/registry/constants.ts#L42) vs [builder.ts:36](../../../packages/shadcn/src/registry/builder.ts#L36)).
T: resolve a security-adjacent ambiguity without assuming intent.
A: documented both readings with anchors, resisted "fixing" it (override might be an intentional self-hosting feature), and drove it to a maintainer decision + a pinning test.
R: turned an ambiguity into a specified, tested behavior.
Senior-signal: didn't code first — asked whose bug it was.
Resume bullet: *Surfaced a spec-vs-code contradiction in a security-adjacent path and drove it to a tested decision.*

## Story 7: Reliability without infrastructure
Prompts: "made something more reliable" / "handled failure gracefully."
Source: [03/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md).
S: an install command with no transaction could leave partial state on crash.
T: reason about reliability options.
A: analyzed how the system already substitutes ordering + idempotency + receipts + backups for atomicity; scoped a staged/resumable design as opt-in and — critically — recommended *measuring partial-install frequency first* before building it.
R: a defensible reliability plan that didn't over-engineer.
Senior-signal: was willing to conclude "maybe don't build it yet."
Resume bullet: *Evaluated transactional installs and scoped them opt-in after weighing real failure frequency.*

## Story 8: A mistake you made
Prompts: "a time you were wrong" / "a mistake and what you learned."
Source: honest version of the stale-artifact trap ([05/02](../05-quality-engineering/02-writing-tests-here.md), Build #1).
S: edited CLI source, ran the integration tests, saw them pass, assumed my change worked.
T: (in hindsight) verify what I was actually testing.
A: realized tests run the *built* `dist` ([helpers.ts:11](../../../packages/tests/src/utils/helpers.ts#L11)) — I'd been testing old code; rebuilt, the tests failed, I fixed the real issue.
R: adopted "rebuild before integration tests" as a habit and (would) add a note to CONTRIBUTING (Ticket 7).
Senior-signal: the lesson is a *process* change, not "I'll be more careful."
Resume bullet: *Learned to verify test artifacts after a build-staleness trap; documented the seam for others.*

## Story 9: Improving developer experience for others
Prompts: "made your team more productive" / "an improvement beyond your assigned work."
Source: [Ticket 1](../06-contribution-practice/01-good-first-tickets.md) / [Ticket 13](../06-contribution-practice/01-good-first-tickets.md).
S: two silent failures (dropped auth header, missing-component preview) cost every debugger the same wasted hour.
T: reduce time-to-diagnosis.
A: turned silent failures into named messages (warn on unresolved env var; include the style in the "not found" message) — small diffs, big DX payoff.
R: the *next* person narrows in one step instead of ten.
Senior-signal: recognized that in a tool where the user is the only sensor, error messages are the highest-leverage observability.
Resume bullet: *Converted silent failures into actionable messages, cutting repeat debugging time.*

## Story 10: Proposing a larger change well
Prompts: "drove a significant technical change" / "a proposal you championed."
Source: [Project 1 / RFC](../06-contribution-practice/03-senior-build-projects.md).
S: module-level state (fetch cache, header context) built for a one-shot CLI was now shared across concurrent MCP tool calls.
T: propose a fix for a cross-call leakage hazard without breaking the CLI.
A: wrote an RFC — problem with a *failing concurrency test* as evidence, a `RegistrySession` design, the AsyncLocalStorage alternative addressed, a stepwise migration behind compatibility shims, and rollback.
R: a proposal reviewers could evaluate on its merits, test-first.
Senior-signal: proved the hazard before proposing the fix; made the change shippable in reversible steps.
Resume bullet: *Authored an RFC to scope shared mutable state per-operation, evidenced by a concurrency test and shipped behind compat shims.*

---

Rehearsal check for each: under 2 minutes? Uses "I" not "we" for your actions? Ends on impact? Cites something concrete (a test, an anchor, a behavior change)? Map each story to multiple prompts — Story 6 also answers "conflict," Story 7 also answers "leadership/judgment." Bring 5 polished stories to any interview; these ten give you coverage across every common prompt.
