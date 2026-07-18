# Runtime and Tooling Map

## Toolchain (all versions from manifests; commands inferred unless noted)

| Tool | Role | Evidence |
| --- | --- | --- |
| pnpm 9.0.6 | package manager, workspace linking | [`packageManager`](../../../package.json#L44); CI pins it ([test.yml:27-28](../../../.github/workflows/test.yml#L27-L28)) |
| turbo 1.x | task runner across workspaces (`build`, `dev`, `lint`, `typecheck` cascade) | [package.json:16-35](../../../package.json#L16-L35), [turbo.json](../../../turbo.json) |
| tsup | bundles the CLI to `dist/` (ESM) | [packages/shadcn/package.json:65-66](../../../packages/shadcn/package.json#L65-L66), [tsup.config.ts](../../../packages/shadcn/tsup.config.ts) |
| Next.js 16 (turbopack dev) | the site | [apps/v4/package.json:7, 63](../../../apps/v4/package.json#L63) |
| **Bun** | runs the registry build script only | `bun run ./scripts/build-registry.mts` ([apps/v4/package.json:17](../../../apps/v4/package.json#L17)); CI installs it ([test.yml:42-43](../../../.github/workflows/test.yml#L42-L43)) |
| tsx | runs the other v4 scripts (icons, capture, validate) | [apps/v4/package.json:16-20](../../../apps/v4/package.json#L16-L20) |
| vitest 2 | unit + integration tests | [vitest.workspace.ts](../../../vitest.workspace.ts), per-package `vitest.config.ts` |
| start-server-and-test | choreographs server-dependent test runs | [package.json:40](../../../package.json#L40) |
| changesets | versioning/release of the `shadcn` package | [package.json:36-38](../../../package.json#L36-L38), [release.yml](../../../.github/workflows/release.yml) |
| fumadocs | MDX docs framework (content, search, page tree) | [apps/v4/package.json:52-55](../../../apps/v4/package.json#L52-L55), postinstall `fumadocs-mdx` (L22) |
| eslint 9 + prettier (+ tailwind plugins) | lint/format; import order is *enforced config*, not habit | [apps/v4/package.json:109-148](../../../apps/v4/package.json#L109-L148) |

Three JS runtimes in one repo (Node for CLI/site, Bun for the build script, browser for the client) — be ready to say *why that's a cost*: version skew, different module semantics, contributors needing all three installed.

## Command cheat rows (see also [09-reference/command-cheatsheet.md](../09-reference/command-cheatsheet.md))

```bash
pnpm install            # inferred — install all workspaces
pnpm v4:dev             # inferred — site at :4000 (+ icon watcher)
pnpm shadcn:build       # inferred — build CLI to dist/
pnpm shadcn <args>      # inferred — run built CLI against LOCAL registry (:4000)
pnpm shadcn:prod <args> # inferred — run built CLI against production registry
pnpm registry:build     # inferred — full registry pipeline (needs Bun)
pnpm test               # inferred — registry build + server + all vitest suites (this is what CI runs)
pnpm check              # inferred — lint + typecheck + format:check via turbo
```

## Runtime boundaries

| Boundary | Lives in | Notes |
| --- | --- | --- |
| **User's shell process** | `packages/shadcn/dist` | short-lived; reads user cwd, writes user files; env: `REGISTRY_URL`, `SHADCN_TEMPLATE_DIR`, `https_proxy` ([fetcher.ts:20-22](../../../packages/shadcn/src/registry/fetcher.ts#L20-L22)), registry auth tokens |
| **MCP server process** | same package, `mcp` command | long-lived stdio server; inherits all module-level state caveats (cache, context) |
| **Next server (build time)** | apps/v4 | almost everything is `force-static` — "server" code mostly runs at build |
| **Next server (runtime)** | apps/v4 | search route, og images, view iframes; RSC rendering |
| **Browser** | apps/v4 client components | only components with `"use client"`; grep for the directive to enumerate the hydration surface |
| **Build scripts** | apps/v4/scripts via Bun/tsx | Node-API-heavy (fs, child_process, os) — never imported by app code |

## Environment variables (high level, no secrets)

| Var | Consumer | Effect |
| --- | --- | --- |
| `REGISTRY_URL` | CLI ([constants.ts:4-5](../../../packages/shadcn/src/registry/constants.ts#L4-L5)) | swap registry backend (the dev/test seam) |
| `SHADCN_TEMPLATE_DIR` | CLI create-project ([templates](../../../packages/shadcn/src/utils/create-project.ts)) | use local templates instead of published |
| `https_proxy` | fetcher | corporate proxy support |
| `${ANYTHING}` in registries config | builder ([env.ts](../../../packages/shadcn/src/registry/env.ts)) | auth token substitution |
| `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_V0_URL` | site | set in CI ([test.yml:11-13](../../../.github/workflows/test.yml#L11-L13)) |
| `CI`, `FORCE_COLOR` | CLI/tests | prompt and color behavior ([helpers.ts:44-46](../../../packages/tests/src/utils/helpers.ts#L44-L46)) |

Interview angle: "monorepo tooling" questions (task graphs, why turbo caches, why tests need built artifacts) and the classic "what happens when you run `npx shadcn`" — trace: npx resolves the package → `bin` → `dist/index.js` → commander. Drill: run `pnpm shadcn --help` (inferred) and map each listed command to its file in `src/commands/`.
