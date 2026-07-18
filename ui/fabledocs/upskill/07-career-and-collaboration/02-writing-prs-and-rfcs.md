# Writing PRs and RFCs

This repo uses conventional commits (commitlint, [package.json:49-50](../../../package.json#L49-L50)), changesets for versioning ([package.json:36](../../../package.json#L36)), and signed commits (a CI workflow enforces it: [signed-commits.yml](../../../.github/workflows/signed-commits.yml)). Read [CONTRIBUTING.md](../../../CONTRIBUTING.md) before your first PR.

## Commit messages

Conventional format: `type(scope): summary`. Types you'll use: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`. Scope is usually the package or area.

```
fix(registry): evict rejected promises from fetch cache

A rejected fetch promise stayed cached for the process lifetime,
so one transient network error poisoned that URL until restart —
noticeable under the long-lived MCP server. Delete the cache entry
on rejection so the next call retries.
```

Why the body matters here: the *what* is in the diff; the body carries the *why* and the blast radius (MCP). A reviewer approving this needs the MCP context to judge severity.

## PR description template (tailored to this repo)

```markdown
## What
One-paragraph summary. Which command/flow/layer.

## Why
The problem, with anchors: `packages/shadcn/src/registry/fetcher.ts:45-51`.
Link the issue if one exists.

## How
Approach + one rejected alternative. Note if it touches a public surface
(argv, registryItemSchema, exports map, components.json) — those need extra scrutiny.

## Testing
- [ ] Unit: <which *.test.ts, what it asserts>
- [ ] Integration: <fixture + assertion> if I/O behavior changed
- [ ] `pnpm check` (lint + typecheck + format) passes
- Commands run + results (paste real output).

## Risk & rollback
Blast radius (who breaks?). How to revert (flag? additive? shim?).

## Follow-ups
Anything intentionally left out of scope.
```

A changeset ([changesets docs in repo](../../../.changeset)) is required for changes to the `shadcn` package — it declares the semver bump and generates the changelog. Say which bump (patch/minor/major) and why in the PR.

## When to write an RFC instead of a PR

Write an RFC first when the change touches a **public contract** or has a **large blast radius**:
- registry item schema shape ([schema.ts:179-191](../../../packages/shadcn/src/registry/schema.ts#L179-L191)) — thousands of authors.
- `components.json` format ([schema.ts:28-62](../../../packages/shadcn/src/registry/schema.ts#L28-L62)).
- CLI argv surface / new command.
- a new item type, a new config file format (Review Kata 3), a cross-cutting refactor (Project 1).

Rule of thumb: if a maintainer could reasonably say "we don't want this at all," an RFC saves you from writing code that gets rejected on principle.

## RFC template (one page)

```markdown
# RFC: <title>

## Problem
What's broken/missing, with anchors and evidence (a failing test, an issue, a metric).

## Goals / Non-goals
Explicitly what this does NOT try to do.

## Proposal
The design. Data shapes, new modules, changed contracts.

## Alternatives considered
At least one, with why it lost. (Reviewers trust proposals that show the roads not taken.)

## Migration
Step-by-step, each step shippable. Backward-compat window. Schema/JSON-Schema sync if relevant.

## Testing
Including the failing-test-first case if it's a fix; parity suite if it's a refactor.

## Rollback
How a bad version is undone.

## Blast radius
Who is affected, and how badly if it goes wrong.

## Open questions
The honest unknowns.
```

## Worked example: turn Project 1 into an RFC

Problem: module-level fetch cache + header context ([context.ts](../../../packages/shadcn/src/registry/context.ts), [fetcher.ts:24](../../../packages/shadcn/src/registry/fetcher.ts#L24)) shared across concurrent MCP tool calls → potential token/data cross-talk. Evidence: a concurrency test (write it, attach the failing output). Proposal: `RegistrySession`. Alternative: AsyncLocalStorage (rejected: harder to test, implicit). Migration: session+shims → route CLI → route MCP → deprecate shims. Rollback: shims. Blast radius: internal; behavior identical for single-command CLI. That's a mergeable RFC.

Drill: write the full PR description for junior Ticket 3 (evict rejected promises) using the template — including a real (inferred) command block and the changeset bump. Self-grade — Strong: the "Why" names the MCP blast radius, the testing section specifies the failing-then-succeeding msw mock, and the risk section is honest about retry-storm avoidance.

Interview angle: "how do you propose a large change?" and "walk me through a PR you're proud of" — the RFC discipline (alternatives, migration, rollback, blast radius) *is* the mid-to-senior answer. Feeds STAR stories in [08/06](../08-interview-prep/06-behavioral-star-stories.md).
