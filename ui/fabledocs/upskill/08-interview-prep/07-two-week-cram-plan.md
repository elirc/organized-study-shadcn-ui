# Two-Week Cram Plan

Assumes ~2-3 focused hours/day. Adjust density to taste, but keep the *shape*: fundamentals early, simulations late, stories throughout, two self-assessment checkpoints. Everything references files already in this curriculum.

## Week 1 — build the evidence locker

**Day 1 — Orient.** [Fast track](../00-fast-track.md) end to end (run it if you can). Read [01/01 system-map](../01-codebase-cartography/01-system-map.md) + [01/03 glossary](../01-codebase-cartography/03-domain-glossary.md). Deliverable: define registry/item/style/base/block aloud in 60s.

**Day 2 — The core flow.** [01/05 Flow 1 (add) + Flow 2 (resolution)](../01-codebase-cartography/05-key-flows.md). Do the paper topo-sort drill. Deliverable: 2-min whiteboard of "what happens when I run `shadcn add button`."

**Day 3 — JS/TS fundamentals.** [08/01 cards Q1-Q7](01-js-ts-node-deep-dive.md). Record 90-sec answers for Q1 (event loop/cache), Q3 (zod), Q6 (AST vs regex). Self-check: did each have example + tradeoff + failure mode?

**Day 4 — JS/TS fundamentals II + language model.** [08/01 Q8-Q14] + skim [02/01 runtime model](../02-stack-and-language-mastery/01-language-runtime-model.md). Focus: Q8 (module state), Q11 (Kahn's), Q13 (unknown/any). Do one annotation drill ([04/01](../04-code-reading-gym/01-annotation-drills.md) Drill 1 or 2).

**Day 5 — Frontend/RSC.** [08/02 all 12 cards](02-frontend-framework-questions.md) + [02/02 framework mental models](../02-stack-and-language-mastery/02-framework-mental-models.md). Record Q1, Q6, Q11. Do the "enumerate use client" drill.

**Day 6 — API/data + first system-design pass.** [08/03 cards](03-api-and-data-modeling-questions.md) (focus Q2, Q4, Q8) + read [08/04 system design](04-system-design-from-this-repo.md) once, don't perform yet.

**Day 7 — CHECKPOINT + patterns.** Read [03/05 pattern catalog](../03-architecture-and-patterns/05-pattern-catalog.md). Self-assessment (below). Rest of day: re-record any answer that was a "definition" on Days 3-6.

### Day-7 self-assessment
- [ ] Can whiteboard the add flow in 2 min, unprompted, hitting validate/resolve/topo-sort/target-check/transform/CSS-last.
- [ ] Can answer 3 JS + 3 frontend + 3 API cards with example+tradeoff+failure-mode each.
- [ ] Can define the 5 core domain nouns cold.
- [ ] Recognize 6 patterns from the catalog by shape.
If any box is unchecked, spend Day 8 morning there before proceeding.

## Week 2 — perform under pressure

**Day 8 — System design, performed.** Do [08/04](04-system-design-from-this-repo.md) aloud, timed (~40 min), all 5 steps + one variation prompt. Record. Grade against the "scoring yourself" section.

**Day 9 — Debugging rounds.** [08/05 Debugging Rounds 1-3](05-debugging-and-code-review-rounds.md), timed, narrated aloud. Grade on *method visible in narration*.

**Day 10 — Code-review rounds.** [08/05 Review Rounds 1-3]. Practice severity calibration + kind phrasing. Also skim [07/01 review mindset](../07-career-and-collaboration/01-code-review-mindset.md).

**Day 11 — Behavioral.** [08/06 STAR worksheets](06-behavioral-star-stories.md). Fill and rehearse 5 (pick ones covering: hard bug, tradeoff, disagreement, ambiguity, mistake). Time each under 2 min.

**Day 12 — Architecture depth + a second system-design variation.** [03/06 critique](../03-architecture-and-patterns/06-architecture-critique.md) — be able to name 3 strengths, 3 risks, 1 thing you'd refuse to change. Do a second [08/04](04-system-design-from-this-repo.md) variation (multi-tenancy or 10× traffic).

**Day 13 — Mixed mock.** Simulate a full loop in one sitting: 1 system-design (new variation) + 1 debugging round + 1 review round + 2 STAR stories, all timed, all recorded. Note weak spots.

**Day 14 — CHECKPOINT + polish.** Re-do only your Day-13 weak spots. Light review of card headlines. Rest. Don't cram new material the night before.

### Day-14 self-assessment
- [ ] System design: led with the repo's real choice + one alternative + tradeoff at each step; picked and moved on.
- [ ] Debugging: narrated differential diagnosis and "is my observation current?" without prompting.
- [ ] Review: found the real issue, rated severity correctly, phrased it kindly.
- [ ] 5 STAR stories under 2 min, "I" not "we", ending on impact.
- [ ] Can defend any answer under one follow-up question.

## Daily habits (all 14 days)

- One 90-second card answer, recorded and played back (the playback is where the growth is).
- One anchor opened and re-read — keep the code fresh, not just the notes.
- End each session writing tomorrow's single weakest area.

## If you have less time

- **1 week**: Days 1, 2, 3, 5, 6, 8, 11 — core flow, three card sets, one system design, behavioral.
- **1 weekend**: [Fast track](../00-fast-track.md) + [08/04 system design](04-system-design-from-this-repo.md) + [08/01](01-js-ts-node-deep-dive.md) Q1/Q3/Q11 + 3 STAR stories. You'll walk in able to discuss one real codebase with evidence — which beats memorized trivia every time.

The whole point: you leave with **one codebase you can discuss like you own it**. When an interviewer asks anything abstract, you answer with a specific file, a real tradeoff, and a failure mode. That is the mid-level signal, and this repo is unusually rich in it.
