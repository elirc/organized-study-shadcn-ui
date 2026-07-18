# Fast Track — One Weekend

Goal: by Sunday night you can run the CLI against a local registry, trace `shadcn add button` end to end, make one safe change, run one test, and explain the architecture aloud for two minutes.

## Saturday morning — install and run

All commands **inferred** from [`package.json`](../../package.json#L15-L43) and [CI](../../.github/workflows/test.yml) unless noted. Requirements: Node 22, pnpm 9.0.6, Bun (CI installs all three: [test.yml:19-46](../../.github/workflows/test.yml#L19-L46)).

```bash
pnpm install                 # inferred — workspace install
pnpm v4:dev                  # inferred — Next.js site on http://localhost:4000
```

In a second terminal, build and run the CLI against your local registry:

```bash
pnpm shadcn:build            # inferred — tsup build of packages/shadcn
pnpm shadcn add button       # inferred — runs dist/index.js with REGISTRY_URL=http://localhost:4000/r
```

That last script is the key trick of this repo's dev loop: [`packages/shadcn/package.json:69`](../../packages/shadcn/package.json#L69) sets `REGISTRY_URL=http://localhost:4000/r`, and [`constants.ts:4-5`](../../packages/shadcn/src/registry/constants.ts#L4-L5) reads it, so the CLI hits your local site instead of production. One env var swaps the entire backend — that's a **boundary** (a seam where one side can be replaced without the other noticing), and it's also how the integration tests work.

Run the test suite (needs the registry built and the site serving):

```bash
pnpm test                    # inferred — builds registry, starts v4 on :4000, runs vitest (package.json:40)
```

If the full suite is heavy, run the CLI unit tests only: `pnpm shadcn:test` (inferred, [package.json:25](../../package.json#L25)).

## Saturday afternoon — trace two flows

### Flow 1: `shadcn add button` (CLI)

Open these ten files **in this order**. Predict before each: "what does this file need to decide?"

1. [`packages/shadcn/src/index.ts`](../../packages/shadcn/src/index.ts#L22-L48) — commander wires 13 subcommands. 2 min.
2. [`src/commands/add.ts#L33-L69`](../../packages/shadcn/src/commands/add.ts#L33-L69) — zod parses CLI flags. Note: options are validated *before* any work. Why?
3. [`src/commands/add.ts#L157-L211`](../../packages/shadcn/src/commands/add.ts#L157-L211) — no `components.json`? The command offers to run `init` for you. Recovery, not rejection.
4. [`src/utils/add-components.ts#L54-L71`](../../packages/shadcn/src/utils/add-components.ts#L54-L71) — fork: single project vs monorepo workspace.
5. [`src/registry/resolver.ts#L124-L186`](../../packages/shadcn/src/registry/resolver.ts#L124-L186) — fetch items + recursively resolve `registryDependencies`.
6. [`src/registry/resolver.ts#L289-L302`](../../packages/shadcn/src/registry/resolver.ts#L289-L302) — **topological sort** so dependencies install before dependents; themes forced first.
7. [`src/registry/fetcher.ts#L24-L51`](../../packages/shadcn/src/registry/fetcher.ts#L24-L51) — HTTP layer caches *promises*, not results. Pause: what does that buy?
8. [`src/utils/add-components.ts#L100-L155`](../../packages/shadcn/src/utils/add-components.ts#L100-L155) — safety check on file targets, then updaters run in order: dependencies → tailwind config → env vars → fonts → files → CSS last (the comment at [142-143](../../packages/shadcn/src/utils/add-components.ts#L142-L143) explains why CSS is last).
9. [`src/utils/transformers/index.ts#L43-L72`](../../packages/shadcn/src/utils/transformers/index.ts#L43-L72) — every fetched file passes through an AST transformer pipeline (ts-morph) before hitting disk.
10. [`src/utils/is-safe-target.ts#L3-L98`](../../packages/shadcn/src/utils/is-safe-target.ts#L3-L98) — the security boundary: registry JSON declares where files go, so target paths are hostile input.

### Flow 2: a docs page renders a live component (site)

1. [`apps/v4/app/(app)/docs/[[...slug]]/page.tsx#L16-L22`](../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx#L16-L22) — `dynamic = "force-static"`: the whole docs site is prerendered.
2. [`apps/v4/components/component-preview.tsx#L69-L110`](../../apps/v4/components/component-preview.tsx#L69-L110) — server component looks up the demo by name.
3. [`apps/v4/lib/registry.ts#L94-L101`](../../apps/v4/lib/registry.ts#L94-L101) — lookup goes through generated indexes (`__index__.tsx`) with an LRU cache ([16-19](../../apps/v4/lib/registry.ts#L16-L19)).
4. [`apps/v4/components/component-preview-tabs.tsx#L1`](../../apps/v4/components/component-preview-tabs.tsx#L1) — `"use client"`: interactivity (the View Code toggle at [48](../../apps/v4/components/component-preview-tabs.tsx#L48) and [159-169](../../apps/v4/components/component-preview-tabs.tsx#L159-L169)) lives in a client component, composition passes the server-rendered source in as props.

## Sunday — one change, one test, one teach-back

**Small safe change:** in your *generated test project* (not this repo), run `pnpm shadcn add card` and read the emitted file — confirm imports were rewritten to your aliases. Then, in this repo, add one new deprecated entry to [`DEPRECATED_COMPONENTS`](../../packages/shadcn/src/registry/constants.ts#L171-L184) locally, rebuild (`pnpm shadcn:build`), and watch [`add.ts:141-155`](../../packages/shadcn/src/commands/add.ts#L141-L155) block the add with your message. Revert after. You've now touched config-driven behavior without touching logic.

**One test to run:** `pnpm shadcn:test` runs the unit tests colocated with source (e.g. [`resolver.test.ts`](../../packages/shadcn/src/registry/resolver.test.ts) — 2,403 lines for a 743-line module; notice the ratio).

**Teach-back (interview rehearsal):** explain aloud, 2 minutes, no notes: *"When I run `shadcn add button`, what happens?"* Must include: config discovery, registry fetch, dependency resolution + topo sort, AST transforms, target-path validation, updaters, CSS last. Record yourself. If you said "it downloads the component," you described it as a junior; if you said "it resolves a dependency graph and compiles registry source into project-shaped code," you described it as a mid.

## What the fast path skips

Monorepo workspace routing, the registry build pipeline ([build-registry.mts](../../apps/v4/scripts/build-registry.mts)), namespaced third-party registries and auth, the MCP server, fonts/RTL/icon transforms, migrations, and all of interview prep. That's the other 50 files of this curriculum.
