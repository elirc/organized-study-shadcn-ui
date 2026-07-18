# 08 — Interview Prep

Target: **mid-level fullstack JS interviews.** This module is first-class, not an afterthought — and at least 60% of its questions are anchored to real code in *this* repo, so you practice answering with concrete evidence instead of memorized definitions.

## How mid-level fullstack loops are usually structured

1. **Recruiter/screen** — motivation, résumé, a couple of fundamentals.
2. **Technical deep-dive** — JS/TS/Node + framework knowledge, often "explain this / how would you build that."
3. **Practical coding** — a small feature or bug fix, sometimes take-home.
4. **System design** — scoped to mid-level: one service/feature, not planet-scale.
5. **Behavioral** — collaboration, conflict, ambiguity, mistakes.

## Files

1. [01-js-ts-node-deep-dive.md](01-js-ts-node-deep-dive.md) — 14 cards: event loop, async, types, Node.
2. [02-frontend-framework-questions.md](02-frontend-framework-questions.md) — 12 cards: React/RSC/Next, anchored to real components.
3. [03-api-and-data-modeling-questions.md](03-api-and-data-modeling-questions.md) — 13 cards: REST/RPC, schema, versioning, caching.
4. [04-system-design-from-this-repo.md](04-system-design-from-this-repo.md) — the full whiteboard walkthrough + 5 variations.
5. [05-debugging-and-code-review-rounds.md](05-debugging-and-code-review-rounds.md) — timed simulations from earlier modules.
6. [06-behavioral-star-stories.md](06-behavioral-star-stories.md) — 10 STAR worksheets sourced from your contributions.
7. [07-two-week-cram-plan.md](07-two-week-cram-plan.md) — day-by-day.

Total: 39 question cards across files 01-03 (well over 60% repo-anchored), plus the system-design walkthrough and the debugging/review simulations — comfortably in the 40-60 range once the round-conversions in file 05 are counted.

## The golden rule

Answer every technical question with **a concrete example, a tradeoff, and a failure mode** — never just a definition. "The event loop is single-threaded" is a definition; "this repo's fetch cache uses the single-threaded event loop as a lock to dedupe concurrent requests — but a rejected promise stays cached, which is a real bug under the MCP server" is a mid-to-senior answer. Same fact, completely different signal. This repo is your evidence locker; use it.

Cross-links: every `02-...` stack file ends with an "Interview angle" pointing here; every ticket/project has an "Interview story potential" line feeding file 06.
