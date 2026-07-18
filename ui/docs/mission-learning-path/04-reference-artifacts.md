# Mission 25: Write the Docs That Don't Exist

## Doc 1: Junior Onboarding Checklist

- Confirm Node `v20.5.1` from `.nvmrc:1-1`.
- Install with `pnpm install` from `CONTRIBUTING.md:67-71`.
- Run website with `pnpm --filter=v4 dev` from `CONTRIBUTING.md:79-83`.
- Run CLI watcher with `pnpm --filter=shadcn dev` from `CONTRIBUTING.md:85-89`.
- Read folder ownership in `CONTRIBUTING.md:35-41`.
- Read app root providers in `apps/v4/app/layout.tsx:69-117`.
- Read CLI command registration in `packages/shadcn/src/index.ts:22-52`.
- First PR checklist: cite changed files, run relevant package check, avoid generated registry churn unless the change is registry-related, and follow commit format in `CONTRIBUTING.md:144-173`.

## Doc 2: Architecture Guide for New Engineers

Navigate by product boundary. Website routes live in `apps/v4/app`, reusable website components live in `apps/v4/components`, docs content lives in `apps/v4/content`, registry source lives in `apps/v4/registry`, and CLI source lives in `packages/shadcn`, as documented in `CONTRIBUTING.md:35-41`.

Navigate docs features by this path: `apps/v4/source.config.ts:26-39` -> `apps/v4/lib/source.ts:1-7` -> `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156` -> `apps/v4/mdx-components.tsx:443-459` -> feature component.

Navigate CLI install features by this path: `packages/shadcn/src/index.ts:32-45` -> `packages/shadcn/src/commands/add.ts:46-316` -> `packages/shadcn/src/registry/api.ts:94-119` -> `packages/shadcn/src/registry/resolver.ts:124-363` -> `packages/shadcn/src/utils/add-components.ts:34-160`.

## Doc 3: Code Review Checklist

- Does the diff touch route input? Compare to `apps/v4/app/(create)/init/parse-config.ts:9-53`.
- Does the diff touch registry data? Compare to `packages/shadcn/src/registry/schema.ts:6-207`.
- Does the diff fetch remote data? Compare to `packages/shadcn/src/registry/fetcher.ts:30-132`.
- Does the diff write project files? Preserve target validation in `packages/shadcn/src/utils/add-components.ts:447-462`.
- Does the diff alter URL state? Compare Nuqs patterns in `apps/v4/hooks/use-search-registry.ts:31-71` and `apps/v4/app/(app)/create/lib/search-params.ts:241-312`.
- Does the diff alter docs MDX components? Confirm registration in `apps/v4/mdx-components.tsx:443-459`.
- Does the diff change registry styles? Follow `CONTRIBUTING.md:138-143`.

## Doc 4: Debugging Playbook

Docs page missing: check `source.getPage(params.slug)` and `notFound()` in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-79`, then check `content/docs` config in `apps/v4/source.config.ts:26-39`.

MDX component undefined: check import and map in `apps/v4/mdx-components.tsx:1-37` and `apps/v4/mdx-components.tsx:443-459`.

Registry Directory search wrong: check normalization and filtering in `apps/v4/hooks/use-search-registry.ts:8-29`, then pagination clamp and slice in `apps/v4/hooks/use-search-registry.ts:47-56`.

`/init` route failing: check query parsing in `apps/v4/app/(create)/init/parse-config.ts:9-53`, then output validation in `apps/v4/app/(create)/init/route.ts:34-56`.

CLI add failing: check option parsing in `packages/shadcn/src/commands/add.ts:63-69`, registry fetch in `packages/shadcn/src/registry/fetcher.ts:30-132`, resolver in `packages/shadcn/src/registry/resolver.ts:124-363`, and installer in `packages/shadcn/src/utils/add-components.ts:89-155`.

## Doc 5: Change Playbook

1. Branch with a conventional scope from `CONTRIBUTING.md:144-173`.
2. Locate feature entry and data owner before editing.
3. For website docs/UI, change MDX/component/hook files together using the trace in `apps/v4/content/docs/(root)/directory.mdx:1-15`, `apps/v4/components/directory-list.tsx:162-321`, and `apps/v4/hooks/use-search-registry.ts:31-71`.
4. For create params, update schema and URL parser together using `apps/v4/registry/config.ts:92-171` and `apps/v4/app/(app)/create/lib/search-params.ts:43-97`.
5. For CLI registry behavior, update schema/resolver/installer together using `packages/shadcn/src/registry/schema.ts:6-207`, `packages/shadcn/src/registry/resolver.ts:124-363`, and `packages/shadcn/src/utils/add-components.ts:34-160`.
6. Add or update Vitest coverage where behavior crosses a boundary, matching route test style in `apps/v4/app/(create)/init/route.test.ts:26-61`.
7. Run the relevant package commands from `package.json:12-33` or workspace scripts in `apps/v4/package.json:5-20` and `packages/shadcn/package.json:39-57`.

## Doc 6: Senior Ownership Notes

Monitor registry supply-chain risk because community registries are third-party code in `apps/v4/content/docs/(root)/directory.mdx:8-13`, remote registry fetching happens in `packages/shadcn/src/registry/fetcher.ts:30-132`, and file writes happen in `packages/shadcn/src/utils/add-components.ts:135-155`.

Improve Registry Directory test coverage around query reset and page clamping from `apps/v4/hooks/use-search-registry.ts:47-64`.

Improve raw SVG safety around `dangerouslySetInnerHTML` in `apps/v4/components/directory-list.tsx:223-227`.

Leave static docs architecture alone unless product needs runtime personalization; static behavior is explicit in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-22`.

Be careful with generated registry artifacts because contributors are instructed to run `pnpm registry:build` after component changes in `CONTRIBUTING.md:138-143`.

## Doc 7: Interview Walkthrough

Practice answer:

"I worked on a pnpm/Turbo monorepo where the public website and CLI are separate workspaces. The root declares workspace packages in `package.json:7-10`, the contributor guide identifies `apps/v4` and `packages/shadcn` in `CONTRIBUTING.md:35-41`, and the CLI registers commands in `packages/shadcn/src/index.ts:22-52`."

"The website is a Next.js/Fumadocs app. Docs are loaded from `content/docs` in `apps/v4/source.config.ts:26-39`, exposed through `apps/v4/lib/source.ts:1-7`, and rendered by a static catch-all docs route in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-156`."

"A good feature trace is the Registry Directory. Navigation points to `/docs/directory` in `apps/v4/lib/config.ts:11-36`, MDX mounts `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:1-15`, the hook filters JSON in `apps/v4/hooks/use-search-registry.ts:3-71`, and the component renders rows and pagination in `apps/v4/components/directory-list.tsx:162-321`."

"The CLI install path validates, resolves, and mutates. `add` parses CLI options in `packages/shadcn/src/commands/add.ts:33-69`, registry items are fetched and parsed in `packages/shadcn/src/registry/resolver.ts:68-109`, dependencies are resolved and merged in `packages/shadcn/src/registry/resolver.ts:124-363`, and project files/CSS/dependencies are updated in `packages/shadcn/src/utils/add-components.ts:34-160`."

