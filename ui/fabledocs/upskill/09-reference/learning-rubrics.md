# Learning Rubrics

Rubrics in *observable behaviors*, not vague traits ("good at architecture" is unfalsifiable; "can name the invariant a merge depends on" is checkable). Self-assess honestly against this repo. The "Interview-ready" column is the bar for a mid-level offer.

## Skill 1: Codebase navigation

| Level | Observable behavior | Interview-ready |
| --- | --- | --- |
| Junior | Finds a file when told its name; reads top-to-bottom | Can locate where `add` starts ([index.ts](../../../packages/shadcn/src/index.ts)) |
| Mid | Enters via manifests/entry points; traces one flow across layers | Traces `add button` through resolver → updaters → transformers unaided |
| Senior | Builds a public/private surface map day one; predicts where risk lives | Names the 3 places v0 logic leaks ([R11](risk-register.md)) without a grep |
| Self-check | ☐ mapped the repo before editing ☐ read tests to learn contracts ☐ can whiteboard one flow | ✅ = all three |

## Skill 2: Reading for invariants and failure modes

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Describes what code does line by line | Explains what `resolveRegistryTree` returns |
| Mid | Identifies hidden dependencies (module state, call order) and one failure mode with the line | Spots that deepmerge order depends on the topo sort above it ([resolver.ts:304-330](../../../packages/shadcn/src/registry/resolver.ts#L304-L330)) |
| Senior | States the invariant in one sentence, names who breaks if violated, proposes the pinning test | "Non-theme cssVars override theme cssVars; nothing enforces it but sort order; here's the test" |
| Self-check | ☐ predict invariant before reading ☐ find hidden deps ☐ propose a test | annotation drills at Strong ([04/01](../04-code-reading-gym/01-annotation-drills.md)) |

## Skill 3: JS/TS/Node fluency

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Recites definitions (event loop, closures, generics) | — |
| Mid | Gives a concrete example + tradeoff for each concept | Explains the promise-cache-as-lock with its rejection caveat ([08/01 Q1](../08-interview-prep/01-js-ts-node-deep-dive.md#q1)) |
| Senior | Connects the concept to a design decision and its alternative | Argues strict-vs-passthrough schema as a versioning policy ([08/01 Q3](../08-interview-prep/01-js-ts-node-deep-dive.md#q3)) |
| Self-check | ☐ every answer has example+tradeoff+failure-mode ☐ can cite a repo anchor | 3+ cards per set at Strong |

## Skill 4: Frontend / React / RSC

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | "Server renders on server" | — |
| Mid | Decides the server/client boundary by capability; places state low | Explains why `ComponentPreview` is a server component and what crosses as props |
| Senior | Names the cost of a misplaced boundary + the composition escape hatch | Contrasts server-highlighted-source vs client-fetch ([08/02 Q2](../08-interview-prep/02-frontend-framework-questions.md#q2)) |
| Self-check | ☐ can enumerate `use client` files and why ☐ explain `asChild`/Slot ☐ SSG tradeoff | Q1/Q6/Q11 at Strong |

## Skill 5: API & data modeling

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Reaches for CRUD + tables reflexively | — |
| Mid | Reads read/write ratio; models the dependency graph; validates at boundaries | Chooses static files for read-dominance; says "topological sort" |
| Senior | Names what a choice forecloses; designs schema evolution | Additive→dual-write→require migration ([08/03 Q2](../08-interview-prep/03-api-and-data-modeling-questions.md#q2)); pivots gracefully on the no-IDOR question |
| Self-check | ☐ can version a JSON contract ☐ model this domain both ways ☐ explain the auth inversion | Q2/Q4/Q8 at Strong |

## Skill 6: Testing & debugging

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Writes a happy-path test; debugs by guessing | Adds a passing integration test |
| Mid | Picks the lowest layer that observes a bug; reproduces before fixing | Knows resolver bugs → unit, alias bugs → integration ([05/01](../05-quality-engineering/01-testing-strategy.md)) |
| Senior | Writes the failing test first; asks "is my observation current?"; adds regression coverage | Narrates differential diagnosis in a timed round ([08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md)) |
| Self-check | ☐ reproduce first ☐ cheapest probe ☐ regression test always | debugging rounds at Strong |

## Skill 7: Architecture judgment

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | "It works" | — |
| Mid | Identifies layers, boundaries, and one leak | Names the updater-fetches-network leak ([03/01](../03-architecture-and-patterns/01-boundaries-and-layers.md)) |
| Senior | Praises precisely, costs every recommendation, refuses some changes with reasons | Lists 3 strengths, 3 risks, 1 refusal ([03/06](../03-architecture-and-patterns/06-architecture-critique.md)) |
| Self-check | ☐ can argue both sides of copy-source ☐ propose a migration+rollback ☐ know what NOT to change | critique + katas at Strong |

## Skill 8: Collaboration & communication

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Asks broad questions; PRs without context | — |
| Mid | Attaches a hypothesis to questions; writes PRs with why/test/risk | Uses the "I tried X" ladder ([07/03](../07-career-and-collaboration/03-maintainer-communication.md)) |
| Senior | Disagrees while yielding the decision; RFCs large changes; reviews kindly with correct severity | Separates reasoning from decision-ownership; rates blocking vs nit correctly |
| Self-check | ☐ minimal repros ☐ severity-calibrated reviews ☐ RFC for public-contract changes | 5 STAR stories under 2 min, "I" not "we" |

## How to use these

1. **Baseline now**: rate yourself per skill (junior/mid/senior) — be harsh. Most people are one level lower than they think on Skills 2, 7, and 8.
2. **Target the gaps**: the jump from Mid to Senior is almost always "names the invariant/tradeoff/alternative unprompted" and "proposes the test." Every module's Strong rubric drills exactly that.
3. **Re-assess at Day 7 and Day 14** of the [cram plan](../08-interview-prep/07-two-week-cram-plan.md).
4. **Interview-ready = the whole right column checked.** That's a defensible mid-level candidate: not someone who defines concepts, but someone who discusses one real codebase with evidence, tradeoffs, and failure modes.

The single highest-leverage habit for climbing every rubric: before reading any piece of code, write "the invariant is probably ___" and "this breaks when ___," then grade your guess. That one drill converts passive reading into the judgment interviews actually test.
