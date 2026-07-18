# Command Cheatsheet

All commands **inferred** from [`package.json`](../../../package.json#L15-L43), [`apps/v4/package.json`](../../../apps/v4/package.json#L5-L23), [`packages/shadcn/package.json`](../../../packages/shadcn/package.json#L64-L81), and CI unless marked. None were executed in this environment; CI runs `pnpm test` for real ([test.yml:48](../../../.github/workflows/test.yml#L48)). Requirements: Node 22, pnpm 9.0.6, Bun.

## Install & setup

| Command | Does | Source |
| --- | --- | --- |
| `pnpm install` | install all workspaces | inferred |
| `corepack enable` | pin pnpm 9.0.6 | inferred from [packageManager](../../../package.json#L44) |

## Dev

| Command | Does | Source |
| --- | --- | --- |
| `pnpm dev` | all workspaces in parallel (turbo) | [package.json:20](../../../package.json#L20) |
| `pnpm v4:dev` | site on :4000 + icon watcher | [package.json:26](../../../package.json#L26), [apps/v4:7](../../../apps/v4/package.json#L7) |
| `pnpm shadcn:dev` | watch-build the CLI (tsup --watch) | [package.json:21](../../../package.json#L21) |
| `pnpm shadcn <args>` | run built CLI vs **local** registry (:4000) | [package.json:22](../../../package.json#L22), env at [packages/shadcn:69](../../../packages/shadcn/package.json#L69) |
| `pnpm shadcn:prod <args>` | run built CLI vs **production** registry | [package.json:23](../../../package.json#L23) |

## Build

| Command | Does | Source |
| --- | --- | --- |
| `pnpm build` | build all (turbo) | [package.json:16](../../../package.json#L16) |
| `pnpm shadcn:build` | build CLI to `dist/` | [package.json:24](../../../package.json#L24) |
| `pnpm v4:build` | registry build + `next build` | [package.json:27](../../../package.json#L27) |
| `pnpm registry:build` | full registry pipeline (needs Bun) | [package.json:17](../../../package.json#L17), [apps/v4:17](../../../apps/v4/package.json#L17) |

## Quality gates

| Command | Does | Source |
| --- | --- | --- |
| `pnpm check` | lint + typecheck + format:check (turbo) | [package.json:35](../../../package.json#L35) |
| `pnpm lint` / `pnpm lint:fix` | eslint across workspaces | [package.json:28-29](../../../package.json#L28-L29) |
| `pnpm typecheck` | `tsc --noEmit` across workspaces | [package.json:31](../../../package.json#L31) |
| `pnpm format:write` / `format:check` | prettier | [package.json:32-33](../../../package.json#L32-L33) |

## Test

| Command | Does | Source |
| --- | --- | --- |
| `pnpm test` | registry build + server + all suites (**what CI runs**) | [package.json:40](../../../package.json#L40) |
| `pnpm shadcn:test` | CLI unit tests (vitest run) | [package.json:25](../../../package.json#L25), [packages/shadcn:78](../../../packages/shadcn/package.json#L78) |
| `pnpm test:dev` | non-shadcn suites, forced | [package.json:39](../../../package.json#L39) |
| `pnpm test:apps` | build test apps from templates | [package.json:42](../../../package.json#L42) |
| `pnpm validate:registries` | schema-validate published registries | [package.json:41](../../../package.json#L41) |

Run a single CLI unit file (inferred vitest): `pnpm --filter=shadcn test <pattern>`. Verify the exact filter name against [packages/shadcn/package.json](../../../packages/shadcn/package.json) before relying on it.

## Registry authoring (third-party, via the published CLI)

| Command | Does | Source |
| --- | --- | --- |
| `npx shadcn@latest init` | scaffold config | [commands/init.ts](../../../packages/shadcn/src/commands/init.ts) |
| `npx shadcn@latest add <name\|url\|@ns/item>` | install items | [commands/add.ts](../../../packages/shadcn/src/commands/add.ts) |
| `npx shadcn@latest add --dry-run\|--diff\|--view` | preview without writing | [add.ts:60-62](../../../packages/shadcn/src/commands/add.ts#L60-L62) |
| `npx shadcn@latest build [registry.json]` | compile a registry to `public/r` | [commands/build.ts](../../../packages/shadcn/src/commands/build.ts) |
| `npx shadcn@latest search <@ns>` | search a registry | [commands/search.ts](../../../packages/shadcn/src/commands/search.ts) |
| `npx shadcn@latest mcp` | run the MCP server | [commands/mcp.ts](../../../packages/shadcn/src/commands/mcp.ts) |

## Release (maintainers)

| Command | Does | Source |
| --- | --- | --- |
| `pnpm release` | changeset version bump | [package.json:36](../../../package.json#L36) |
| `pnpm pub:beta` / `pub:release` | publish CLI (beta / stable) | [package.json:37-38](../../../package.json#L37-L38) |

## Env vars (dev/test seams)

| Var | Effect | Source |
| --- | --- | --- |
| `REGISTRY_URL` | which registry the CLI fetches | [constants.ts:4-5](../../../packages/shadcn/src/registry/constants.ts#L4-L5) |
| `SHADCN_TEMPLATE_DIR` | local templates for create-project | [packages/shadcn:69](../../../packages/shadcn/package.json#L69) |
| `https_proxy` | proxy for fetches | [fetcher.ts:20-22](../../../packages/shadcn/src/registry/fetcher.ts#L20-L22) |
| `${TOKEN}` in registries config | auth header substitution | [env.ts](../../../packages/shadcn/src/registry/env.ts) |

Debugging (inferred): `node --inspect-brk packages/shadcn/dist/index.js add button`; `pnpm dlx @modelcontextprotocol/inspector node dist/index.js mcp` ([packages/shadcn:80](../../../packages/shadcn/package.json#L80)).
