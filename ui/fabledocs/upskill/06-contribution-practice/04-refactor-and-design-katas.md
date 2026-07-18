# Refactor and Design Katas

Ten senior katas. Unlike tickets, these have no "right" PR — they train judgment. Each states the exercise and self-grading criteria. Do them on paper or in a scratch branch.

---

## Kata 1: Fix the boundary leak (updater fetches)

Exercise: `updateFiles` calls `getRegistryBaseColor` — network — from inside the application layer ([update-files.ts:81-86](../../../packages/shadcn/src/utils/updaters/update-files.ts#L81-L86)). Design a fix that keeps updaters free of network.
Self-grade — Strong: baseColor threaded in via the resolved tree ([resolver.ts:346-357](../../../packages/shadcn/src/registry/resolver.ts#L346-L357)) or passed by the orchestrator; you identified every caller of updateFiles; you noted the perf change (one fewer redundant fetch, already cached anyway) and the test that pins it.

## Kata 2: Outbox/eventing change — decouple CSS-write timing

Exercise: CSS is written last so a file watcher rebuilds once ([add-components.ts:142-155](../../../packages/shadcn/src/utils/add-components.ts#L142-L155)) — an *implicit* ordering contract. Redesign so the invariant is explicit and enforced (not just comment-documented).
Self-grade — Strong: you propose encoding order as data (an ordered updater list with CSS pinned last by construction) so reordering is a compile/test error, not a silent regression; you write the test that fails if CSS isn't last.

## Kata 3: Split a module (update-files.ts is 1,130 lines)

Exercise: decompose [update-files.ts](../../../packages/shadcn/src/utils/updaters/update-files.ts) along seams (path resolution, overwrite policy, transform invocation, env handling) without behavior change.
Self-grade — Strong: seams chosen by *responsibility*, each independently testable; you name what stays coupled and why; migration is mechanical with the existing tests as the safety net; you resist splitting where cohesion is real.

## Kata 4: Remove duplication (TARGET_ALIAS_KEYS)

Exercise: the same const+type lives in two files ([add-components.ts:258](../../../packages/shadcn/src/utils/add-components.ts#L258), [update-files.ts:43](../../../packages/shadcn/src/utils/updaters/update-files.ts#L43)). Deduplicate — or argue against it.
Self-grade — Strong: you can argue *both* sides (shared invariant vs coincidental equality creating coupling), pick one, and state the maintainer's likely objection. Merely extracting the constant is Basic.

## Kata 5: Improve type safety (workspaceConfigSchema key)

Exercise: `z.record(configSchema)` has a TODO admitting the key is stringly-typed ([schema.ts:77-79](../../../packages/shadcn/src/registry/schema.ts#L77-L79)). Design a typed key without a breaking change.
Self-grade — Strong: you weigh a typed union of known keys vs template-literal types vs leaving the TODO; you identify what *breaks* if you constrain it (third-party workspace configs?) and why the author left it — the comment is a gift, read it.

## Kata 6: Design a migration (add required field to registry items)

Exercise: add a required `license` field to every registry item. Design the rollout so no third party breaks.
Self-grade — Strong: additive-optional first → dual-write window → require later; JSON Schema updated in lockstep; the `Accept: v1` media type ([fetcher.ts:54](../../../packages/shadcn/src/registry/fetcher.ts#L54)) reserved as the v2 escape hatch; you state the blast radius (new installs only) and rollback (publish a revert). See [03/02](../03-architecture-and-patterns/02-data-model-and-persistence.md).

## Kata 7: Reduce N+1 (search's serial registry loop)

Exercise: [search.ts:22-37](../../../packages/shadcn/src/registry/search.ts#L22-L37) fetches registries sequentially. Make it concurrent.
Self-grade — Strong: bounded concurrency (not naive `Promise.all` over unbounded registries); you preserve or consciously drop result ordering and know whether pagination depends on it ([search.ts:47-58](../../../packages/shadcn/src/registry/search.ts#L47-L58)); you note failure semantics change (one registry down — fail all or partial?).

## Kata 8: Write an RFC (the RegistrySession, Project 1)

Exercise: write the one-page RFC that would get Project 1 approved.
Self-grade — Strong: problem stated with the concurrency-hazard evidence; migration in shippable steps; test-first plan; explicit rollback; the "why not AsyncLocalStorage" alternative addressed. Use [07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md).

## Kata 9: Review a flawed PR (pick a Kata from 04/04)

Exercise: take Review Kata 6 (DFS-replaces-Kahn) and write the full review as if on GitHub — findings, severity, and a *kind* blocking comment that still lands.
Self-grade — Strong: you demand the cycle-behavior test before any opinion on line count; your tone invites a fix rather than defending it; you distinguish "this is wrong" from "I'd have done it differently."

## Kata 10: Teach it — the 5-minute architecture talk

Exercise: prepare a 5-minute whiteboard explaining "how shadcn installs a component" to a new hire, using no notes.
Self-grade — Strong: you hit config → resolve+topo-sort → validate targets → transform → write (CSS last) with the *why* of each, in five minutes, and you can field "what if the registry is malicious?" and "what if two components conflict?" without flailing. This is the same performance as the [system-design round](../08-interview-prep/04-system-design-from-this-repo.md) and the ultimate proof you own the codebase.

---

Meta-grade for the whole set: you're at senior level on these when you consistently (a) argue against your own first instinct, (b) put the proving test before the fix, (c) name the maintainer's objection unprompted, and (d) sometimes conclude "don't do it" with reasons. Katas 3, 6, and 10 are the highest-signal to rehearse before an interview.
