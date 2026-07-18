# Architectural Cartographer Journal

## First-Pass Mental Model

This repository is a pnpm workspace and Turborepo monorepo, not a single app: the root declares `apps/*` and `packages/*` workspaces in `package.json:7-10`, repeats them in `pnpm-workspace.yaml:1-5`, and explains that `apps/v4` is the website while `packages/shadcn` is the CLI package in `CONTRIBUTING.md:17-41`.

The website is a Next.js App Router app served by the `v4` workspace: the workspace `dev` script runs `next dev --turbopack --port 4000` after icon generation in `apps/v4/package.json:5-14`, and the root `v4:dev` script delegates to that workspace in `package.json:18-21`.

The CLI is a Node command built from `packages/shadcn`: its `bin` points at `./dist/index.js` in `packages/shadcn/package.json:35-36`, its local dev command runs `tsup --watch` in `packages/shadcn/package.json:39-44`, and the source entry wires Commander subcommands in `packages/shadcn/src/index.ts:22-47`.

## Important Discoveries

The documentation site is content-driven. Fumadocs loads MDX from `content/docs` in `apps/v4/source.config.ts:26-39`, `apps/v4/lib/source.ts:1-7` adapts that source to `/docs`, and the docs page renders `doc.body` through the MDX component map in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156`.

The Registry Directory feature is a clean teaching path because it begins as MDX, crosses into React, uses URL state, reads static registry data, and updates the UI without a database. The page includes `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:1-15`; that component is exposed to MDX in `apps/v4/mdx-components.tsx:16-17` and `apps/v4/mdx-components.tsx:443-459`; the list itself uses `useSearchRegistry` in `apps/v4/components/directory-list.tsx:162-205`.

The CLI registry install path is the closest thing to a backend/business workflow. The `add` command validates options and resolves registry items in `packages/shadcn/src/commands/add.ts:33-105`, runs preflight/init/project creation in `packages/shadcn/src/commands/add.ts:137-265`, and delegates installation to `addComponents` in `packages/shadcn/src/commands/add.ts:301-303`.

This codebase does not have a first-party database or ORM layer in the main app. The strongest evidence is architectural: data for docs comes from MDX via `apps/v4/source.config.ts:26-39`, Registry Directory data is imported from JSON in `apps/v4/hooks/use-search-registry.ts:3-6`, and the only "database" mention in the app is a simulated tasks read in `apps/v4/app/(app)/examples/tasks/page.tsx:17`.

This codebase does not have a first-party login/session auth layer protecting app routes. The route handlers inspected parse request data and return public outputs in `apps/v4/app/(create)/init/route.ts:14-66`, `apps/v4/app/(create)/init/v0/route.ts:9-44`, and `apps/v4/app/rss.xml/route.ts:1-39`; registry auth is documented as a feature of external registries in `apps/v4/content/docs/registry/authentication.mdx:3-6`.

## Teaching Anchors Chosen

`apps/v4/app/layout.tsx` is the frontend root anchor because it declares metadata, injects early theme/layout script, and wraps the app in theme, layout, active-theme, Nuqs, tooltip, toast, analytics, and indicator providers in `apps/v4/app/layout.tsx:18-67` and `apps/v4/app/layout.tsx:69-117`.

`apps/v4/app/(app)/docs/[[...slug]]/page.tsx` is the routing/content anchor because it shows static param generation, metadata generation, page lookup, raw MDX extraction, navigation, and MDX rendering in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-22`, `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:24-70`, and `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156`.

`apps/v4/hooks/use-search-registry.ts` is the custom hook anchor because it combines pure filtering, URL query state, pagination, hydration safety, and a setter that resets page when the query changes in `apps/v4/hooks/use-search-registry.ts:8-29` and `apps/v4/hooks/use-search-registry.ts:31-71`.

`packages/shadcn/src/registry/schema.ts` is the TypeScript contract anchor because Zod schemas define config, registry item types, file targets, CSS variables, env vars, fonts, registries, and inferred TypeScript types in `packages/shadcn/src/registry/schema.ts:6-26`, `packages/shadcn/src/registry/schema.ts:28-75`, and `packages/shadcn/src/registry/schema.ts:81-207`.

`packages/shadcn/src/registry/fetcher.ts` is the network boundary anchor because it resolves registry URLs, applies cached promises, attaches auth headers from context, handles proxy agents, maps HTTP status codes to custom errors, and parses JSON in `packages/shadcn/src/registry/fetcher.ts:20-65` and `packages/shadcn/src/registry/fetcher.ts:67-128`.

## Where Readers Get Stuck

A junior engineer may confuse generated registry artifacts with source-of-truth app code because `rg --files` returns thousands of files under `apps/v4/public/r` and style registries, while the core app flow lives in a smaller set of files like `apps/v4/app/layout.tsx:69-117`, `apps/v4/lib/source.ts:1-7`, and `apps/v4/components/directory-list.tsx:162-321`.

A mid-level engineer should slow down at the boundary between static website data and CLI-installable registry data. The site reads local registry entries and file contents in `apps/v4/lib/registry.ts:103-188`, while the CLI resolves remote, namespaced, URL, or local items in `packages/shadcn/src/registry/resolver.ts:68-109` and `packages/shadcn/src/registry/resolver.ts:124-188`.

A senior engineer should be skeptical of unsafe file writes, external registry trust, hydration behavior, and cache invalidation. The docs page warns users to review third-party registry code in `apps/v4/content/docs/(root)/directory.mdx:8-13`, the installer validates target paths before writing in `packages/shadcn/src/utils/add-components.ts:447-462`, and the CLI fetcher caches promises by URL in `packages/shadcn/src/registry/fetcher.ts:24-47`.

## How To Use Checkpoints

For each checkpoint, write an answer with a file path and line range. Strong answers sound like: "This happens in file X lines Y-Z, because function A calls function B with value C." That habit is the difference between remembering a story and reading a system.

