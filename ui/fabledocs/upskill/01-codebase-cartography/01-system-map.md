# System Map

## Shape: pnpm + turbo monorepo, three products, one contract

```
ui/
├── packages/shadcn        # THE CLI — published npm package "shadcn" v4.7.0
│   └── src/
│       ├── index.ts       # entry: commander wires 13 commands
│       ├── commands/      # init, add, apply, diff, docs, view, search,
│       │                  # migrate, info, build, mcp, preset, registry
│       ├── registry/      # client: fetcher, resolver, builder, schema, errors
│       ├── utils/         # config, project detection, updaters/, transformers/
│       ├── preflights/    # per-command precondition checks
│       ├── mcp/           # MCP server exposing registry to AI agents
│       ├── migrations/    # migrate command implementations
│       └── preset/        # init presets (base/style/theme bundles)
├── apps/v4                # ui.shadcn.com — Next.js 16 App Router
│   ├── app/               # routes: (app) docs/blocks/charts/colors/create,
│   │                      # (view) block iframes, api/search, og
│   ├── registry/          # SOURCE OF TRUTH: bases/{base,radix}, styles, __index__ (generated)
│   ├── examples/          # demo source per base (generated __index__)
│   ├── content/docs/      # MDX documentation (fumadocs)
│   ├── scripts/           # build-registry.mts pipeline + capture/validate
│   ├── public/r/          # BUILD ARTIFACT: the actual registry JSON the CLI fetches
│   └── lib/, components/  # site plumbing and chrome
├── packages/tests         # integration suite: real CLI binary vs fixtures + local registry
├── templates/             # 10 starter apps (next/vite/astro/react-router/start × app/monorepo)
└── scripts/sync-templates.sh
```

Verified from directory listings and [pnpm-workspace.yaml](../../../pnpm-workspace.yaml) / [package.json workspaces](../../../package.json#L11-L14).

## Dependency direction (the important arrow)

```
apps/v4 ──depends on──► shadcn (npm: "shadcn": "4.7.0", apps/v4/package.json:79)
   │                        ▲
   │ builds public/r/*      │ fetches public/r/* at runtime
   ▼                        │
static registry JSON ───────┘
```

The site imports the CLI **as a library** (`shadcn/schema`, `shadcn/utils` — [blocks.ts:3](../../../apps/v4/lib/blocks.ts#L3), [build-registry.mts:10-16](../../../apps/v4/scripts/build-registry.mts#L10-L16)), and the CLI consumes the site's **build output** over HTTP. Circular at the system level, acyclic at the code level — a distinction worth being able to articulate.

## Ownership map

| Area | Owns | Must NOT own |
| --- | --- | --- |
| `packages/shadcn/src/commands` | argv parsing, prompts, exit codes, orchestration | business logic (delegates to utils/registry) |
| `packages/shadcn/src/registry` | fetching, auth, resolution, schema — everything about *what* to install | anything about *where/how* files land |
| `packages/shadcn/src/utils/updaters` | *how* changes hit the user project (files, css, deps, env, fonts) | network |
| `packages/shadcn/src/utils/transformers` | per-file source adaptation (pure-ish: AST in, AST out) | file I/O beyond temp files |
| `apps/v4/registry/bases` | authored component source (radix + base variants) | generated output (`__index__`, `public/r`) |
| `apps/v4/scripts` | compilation of authored source → all artifacts | runtime rendering |
| `packages/tests` | black-box behavior of the shipped binary | unit-level logic (lives next to source) |

## Public interfaces vs private internals

**Public (breaking these breaks strangers):**
- CLI argv surface: command names/flags ([index.ts:32-45](../../../packages/shadcn/src/index.ts#L32-L45)).
- Registry item JSON shape: [`registryItemSchema`](../../../packages/shadcn/src/registry/schema.ts#L179-L191) — thousands of third-party registries publish against it. Note the sync warning comment at [schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4).
- Package exports: `shadcn/{registry,schema,mcp,utils,icons,preset}` ([package.json:30-62](../../../packages/shadcn/package.json#L30-L62)).
- Registry URL layout: `/r/styles/{style}/{name}.json`, `/r/index.json`, `/r/registries.json`, `/r/colors/{base}.json` ([constants.ts:43-45](../../../packages/shadcn/src/registry/constants.ts#L43-L45), [api.ts:162-207](../../../packages/shadcn/src/registry/api.ts#L162-L207)).
- MCP tool names/schemas ([mcp/index.ts:33-120](../../../packages/shadcn/src/mcp/index.ts#L33-L120)).
- `components.json` format ([rawConfigSchema, schema.ts:28-62](../../../packages/shadcn/src/registry/schema.ts#L28-L62)) — it's `.strict()`, so *adding* fields is breaking for old CLIs reading new configs. Sit with that one.

**Private:** everything under `src/` not re-exported; generated `__index__` files; `apps/v4` internals; test helpers.

Transferable skill: in any repo, build this same two-list split on day one. The public list is where review rigor, versioning discipline, and interview stories concentrate.

## Diagram: one install, whole system

```
 user shell          packages/shadcn (process)                 CDN / apps/v4
 ─────────           ─────────────────────────                 ─────────────
 npx shadcn add ──► index.ts ► commands/add.ts
                        │ getConfig(components.json)
                        │ preflight
                        ▼
                    registry/resolver ── fetchRegistry ──► GET /r/styles/new-york-v4/button.json
                        │  (graph + topo sort)      ◄────── item JSON (content inlined)
                        ▼
                    utils/updaters (deps, tailwind, env, fonts, files, css-last)
                        │ transformers (ts-morph)
                        ▼
                    user project files
```

Drill: without looking, redraw this and add where `isSafeTarget` and the overwrite prompt sit. Then check [05-key-flows.md](05-key-flows.md) Flow 1.
