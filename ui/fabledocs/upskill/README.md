# shadcn/ui Upskill Curriculum

A training lab built from this repository for one learner: a junior fullstack JS engineer (React/Node/TS CRUD experience) who wants to reach mid-level fast, build senior judgment, and pass interviews for mid-level fullstack roles. Every module teaches two things at once: **how this repo works** (exact files, exact lines) and **the transferable skill** (why the pattern exists, when it fails, and how to talk about it in an interview).

## What this repo is

This is the **shadcn/ui monorepo** — the source of ui.shadcn.com and the `shadcn` npm CLI. It is *not* a component library you install from npm; it is a **code distribution system**. Components live as source files in a registry; the CLI fetches JSON descriptions of them, transforms the code with AST tooling to match *your* project (import aliases, icon library, RTL, Tailwind prefix), and writes the files into your codebase so you own them. Three workspaces matter: [`packages/shadcn`](../../packages/shadcn) (the CLI: commands, registry client, transformers, updaters, an MCP server), [`apps/v4`](../../apps/v4) (Next.js 16 site: docs, component previews, and the build pipeline that generates the static registry JSON), and [`packages/tests`](../../packages/tests) (integration tests that run the real CLI binary against fixture projects and a local registry). Ten starter templates in [`templates/`](../../templates) round it out. There is no database and almost no runtime server logic — the "backend" is static JSON on a CDN, which is itself a design decision worth interrogating (see [08-interview-prep/04](08-interview-prep/04-system-design-from-this-repo.md)).

## How to use it

- **One weekend** — do [00-fast-track.md](00-fast-track.md) only.
- **Two weeks** — fast track, then [01-codebase-cartography](01-codebase-cartography/README.md) + [05-key-flows](01-codebase-cartography/05-key-flows.md), the [pattern catalog](03-architecture-and-patterns/05-pattern-catalog.md), 3 annotation drills, 2 junior tickets.
- **Eight weeks** — modules in order 01 → 08, one mid-level ticket per week from [06-contribution-practice](06-contribution-practice/README.md).
- **Ongoing contribution** — live in [06-contribution-practice](06-contribution-practice/README.md) and [07-career-and-collaboration](07-career-and-collaboration/README.md); use the rest as reference.
- **Interview in two weeks** — go straight to [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md).

## Recommended paths by profile

| Profile | Path |
| --- | --- |
| Brand-new junior | 00 → 01 (all) → 02 → 04 (drills) → 06 (junior tickets) |
| Junior who knows React/TS | 00 → 01/05-key-flows → 03 → 04 → 06 → 08 |
| Mid-level, new to this repo | 01/01-system-map → 01/05-key-flows → 03/06-architecture-critique → 06 (mid tickets) |
| Senior doing architecture review | 03/06-architecture-critique → 09-reference/risk-register.md → 06/04-refactor-and-design-katas |
| Candidate, interview in 2 weeks | [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md) |

## Conventions

- **File anchors** — `path:line-line` or relative markdown links. Anchors were verified against the working tree on 2026-07-11 (see [verification log](09-reference/verification-log.md)). If a line drifted, search the symbol.
- **Fake code is labeled** — every illustrative snippet not from this repo starts with `// Illustrative fake code: not from this repo`. Unlabeled code is real.
- **Commands** — marked **verified** (actually run) or **inferred** (read from `package.json`/CI). In this pass, nearly everything is inferred; CI runs `pnpm test` for real.
- **Drills grade themselves** — each drill ends with Basic/Solid/Strong criteria. Grade honestly; the gap between Solid and Strong is exactly the junior→mid gap.
- **Uncertainty is labeled** — "investigate" and "possible risk" mean *we did not confirm this*. Never repeat those as facts in an interview; present them as questions you'd ask.

## The mindset ladder

- **Junior asks:** "How do I make it work?"
- **Mid-level asks:** "Is this the right pattern? What breaks if the input is hostile, the network flakes, or two things run at once?"
- **Senior asks:** "What does this commit us to? Who pays the cost of this decision in a year, and how do we shrink the blast radius?"

Mid-level interviews test the second and third questions, not the first. Every drill here pushes you up one rung: name the invariant, name the failure mode, name the alternative. This repo is unusually good for that practice because it makes bold, discussable choices — copy-paste code ownership instead of an npm dependency, a static-file registry instead of an API server, AST transforms instead of configuration — and every one of those has a tradeoff you can defend or attack out loud.
