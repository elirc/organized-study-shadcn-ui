# Performance Thinking

Rule zero: **measure first**. Every hotspot below is a *hypothesis with evidence pointers*, not a confirmed fire. The skill being trained: locating where each performance class lives in an unfamiliar system and naming the measurement before the fix.

## Performance domains in this repo

| Domain | Exists here as | First measurement |
| --- | --- | --- |
| CLI latency | `npx` cold start + resolve + fetch + install | `time pnpm shadcn add button` (inferred); `node --cpu-prof dist/index.js` |
| Network | registry fetch fan-out | count requests via local server logs |
| Build throughput | registry pipeline (styles × items) | pipeline's own timing; cache hit rate |
| Server/site | Next build time; LRU behavior | `next build` output; cache stats |
| Bundle | site client JS | `next build` route sizes |
| Memory | in-memory search; whole-index loads | `--heap-prof` under MCP load |

## Likely hotspots, with anchors and the test that would confirm each

1. **Package-manager install dominates `add`** (hypothesis). The updater shells out to npm/pnpm ([update-dependencies.ts](../../../packages/shadcn/src/utils/updaters/update-dependencies.ts)); network + disk heavy. Confirm: timestamp logs around each updater. Implication: micro-optimizing resolver code is wasted effort — this is the Kata 1 lesson.
2. **Serial dependency resolution depth**. Recursion fetches level-by-level ([resolver.ts:366-473](../../../packages/shadcn/src/registry/resolver.ts#L366-L473)); the promise cache dedupes but doesn't flatten rounds. Confirm: request timeline for `add login-01` vs `add button`. Fix-shape if real: batch by level. Note the mitigation that already exists: `Promise.all` fan-out per level ([fetcher.ts:40-51](../../../packages/shadcn/src/registry/fetcher.ts#L40-L51)).
3. **Serial registry loop in search** ([search.ts:22-37](../../../packages/shadcn/src/registry/search.ts#L22-L37)) — N registries = N sequential round trips; MCP agents feel it. Confirm: time `search_items_in_registries` with 3 registries. This is the repo's cleanest "N+1-shaped" issue — say "sequential round trips that could be concurrent" and you've translated the N+1 concept out of SQL.
4. **ts-morph project reuse**. Transformers share one `Project` ([transformers/index.ts:34-36](../../../packages/shadcn/src/utils/transformers/index.ts#L34-L36)) — good; but each file creates a temp source file; per-file parse cost × files per block. Confirm: profile a 20-file block add.
5. **Build pipeline already engineered**: content-hash cache + bounded concurrency ([build-registry.mts:69-99](../../../apps/v4/scripts/build-registry.mts#L69-L99)) — study it as the *model*, measure cache hit rate before touching.
6. **Site LRU sizing**: 500 entries / 5-min TTL ([lib/registry.ts:16-19](../../../apps/v4/lib/registry.ts#L16-L19)) with parallel file reads ([157-168](../../../apps/v4/lib/registry.ts#L157-L168)). Mostly build-time-irrelevant (static export); matters in dev. Low priority — knowing something is low priority is also performance thinking.
7. **Whole-index in memory**: `getShadcnRegistryIndex` pulls the full index ([api.ts:162-171](../../../packages/shadcn/src/registry/api.ts#L162-L171)); fuzzysort over everything ([search.ts:96-104](../../../packages/shadcn/src/registry/search.ts#L96-L104)). Fine at current scale; the [system-design variation "10× items"](../08-interview-prep/04-system-design-from-this-repo.md#variation-prompts-practice-each-for-5-minutes-aloud) is where it breaks.

## How to find the classics here

- **N+1 analog**: grep `for` + `await fetch` (search.ts loop); or watch the local registry's access log during one command.
- **Serial-async**: grep `await` inside loops, then classify each as required-ordering vs accidental (this repo has both, deliberately — [02/01](../02-stack-and-language-mastery/01-language-runtime-model.md)).
- **Expensive renders**: near-zero client JS by design; the audit is "what carries `"use client"` and why" ([02/02 drill](../02-stack-and-language-mastery/02-framework-mental-models.md)).
- **Oversized bundles**: `next build` output per route; suspects are icon libraries (seven icon packages in [apps/v4/package.json:32-37](../../../apps/v4/package.json#L32-L37)) — are they tree-shaken? Measure, don't assume.
- **Unbounded queries analog**: no DB, but "fetch whole index" and "read all block files" are the same shape — look for pagination/limits at data edges ([search pagination exists](../../../packages/shadcn/src/registry/search.ts#L47-L58); index fetch has none).

## Drill

Design (don't run) the experiment that settles hotspot #1 vs #2 for `add login-01`: what do you log, where, and what result pattern implicates which hypothesis? Self-grade — Strong: your design produces a per-phase waterfall from one run and you pre-committed to a decision threshold ("if install > 60% of wall time, close the resolver ticket").

Interview angle: perf questions at mid-level are judged on *method* (measure → localize → fix → re-measure) and vocabulary (waterfall, N+1, cold start, cache hit rate). This file gives you a non-web example of each, which stands out. Cross-link: [08/02 Q9](../08-interview-prep/02-frontend-framework-questions.md), [08/03 Q9](../08-interview-prep/03-api-and-data-modeling-questions.md).
