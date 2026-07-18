# Architectural Cartographer

This suite is a top-down map of this repository for a product owner learning to read, maintain, and explain the system. It treats the repo as two cooperating products: the `apps/v4` Next.js documentation and registry website, and the `packages/shadcn` CLI package that installs registry items into user projects. The monorepo shape is documented in `CONTRIBUTING.md:9-41`, the website workspace scripts are in `apps/v4/package.json:1-44`, and the CLI package entry is in `packages/shadcn/src/index.ts:22-52`.

Use the files in this order:

1. `00-reading-map.md` to build the mental model and choose the first files to read.
2. `01-junior-engineer.md` to learn setup, folders, entry points, components, routes, and TypeScript shapes.
3. `02-mid-level-engineer.md` to trace state, API contracts, CLI registry resolution, and feature behavior.
4. `03-senior-engineer.md` to critique risk, testing, security, performance, and ownership.
5. `04-reference-suite.md` when you are doing real work and need checklists, debugging paths, or a spoken walkthrough.

Every factual statement about the system includes a repo file and line range. When a checkpoint asks a question, answer it in your own words first, then compare your answer to the included self-grade notes. That mirrors real engineering work: first build a hypothesis, then check it against the code.

