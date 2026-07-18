# Reading Map

## Mental Model

Think of this repo as a component library train station. `apps/v4` is the public station with signs, schedules, previews, docs, and a directory; `packages/shadcn` is the dispatch engine that takes a registry item name and installs the right files into a user's project. The station is a Next.js/Fumadocs app rooted at `apps/v4/app/layout.tsx:69-117` and `apps/v4/lib/source.ts:1-7`; the dispatch engine is a Commander CLI rooted at `packages/shadcn/src/index.ts:22-52` and a registry resolver rooted at `packages/shadcn/src/registry/resolver.ts:124-188`.

## Top 10 Files To Read In Order

1. `CONTRIBUTING.md:9-41`  
   Read it first because it names the monorepo shape. Before reading, know that pnpm workspaces can contain multiple packages. After reading, explain why `apps/v4` and `packages/shadcn` are different products.

2. `package.json:7-33`  
   Read it to see workspace scripts and package manager. Before reading, know that root scripts often orchestrate child package scripts. After reading, explain the difference between `dev`, `v4:dev`, and `shadcn:dev`.

3. `apps/v4/package.json:5-44`  
   Read it to understand the website build/dev lifecycle. Before reading, know that Next.js App Router uses file-system routing. After reading, explain why `registry:build` runs before `next build`.

4. `apps/v4/app/layout.tsx:18-117`  
   Read it to find the frontend root. Before reading, know that providers shape everything below them. After reading, explain how theme, layout, URL state, tooltips, toasts, and analytics enter the app.

5. `apps/v4/source.config.ts:1-39` and `apps/v4/lib/source.ts:1-7`  
   Read them together because they define the docs content source. Before reading, know that MDX is content plus JSX. After reading, explain how `content/docs` becomes `/docs`.

6. `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-156`  
   Read it to understand docs routing. Before reading, know that App Router can statically generate dynamic routes. After reading, explain how a slug becomes a page, title, description, navigation, and rendered MDX.

7. `apps/v4/content/docs/(root)/directory.mdx:1-15` and `apps/v4/mdx-components.tsx:443-459`  
   Read them to see MDX call into real React components. Before reading, know that MDX components must be registered. After reading, explain how `<DirectoryList />` becomes executable UI.

8. `apps/v4/hooks/use-search-registry.ts:1-71` and `apps/v4/components/directory-list.tsx:162-321`  
   Read them to trace UI state. Before reading, know that `nuqs` stores React state in the URL. After reading, explain query filtering, page clamping, and pagination clicks.

9. `packages/shadcn/src/index.ts:22-52` and `packages/shadcn/src/commands/add.ts:33-105`  
   Read them to enter the CLI. Before reading, know that Commander commands parse argv and call actions. After reading, explain how `shadcn add button` becomes validated options and registry lookup.

10. `packages/shadcn/src/registry/resolver.ts:68-109`, `packages/shadcn/src/registry/resolver.ts:124-363`, and `packages/shadcn/src/utils/add-components.ts:34-160`  
    Read them to understand installation. Before reading, know that registry items can have dependencies, files, CSS, fonts, and env vars. After reading, explain how registry items become dependency updates, file writes, Tailwind changes, CSS changes, and docs output.

## Three Most Important Data Flows

1. Docs page flow: `source.config.ts` points to `content/docs` in `apps/v4/source.config.ts:26-39`; `loader` exposes it under `/docs` in `apps/v4/lib/source.ts:1-7`; the route fetches `source.getPage(params.slug)` in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-87`; the page renders `<MDX components={mdxComponents} />` in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:144-156`.

2. Registry Directory UI flow: the MDX file mounts `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:1-15`; `DirectoryList` reads URL-backed search state in `apps/v4/components/directory-list.tsx:162-173`; `useSearchRegistry` filters `registry/directory.json` in `apps/v4/hooks/use-search-registry.ts:3-29`; the list renders items and actions in `apps/v4/components/directory-list.tsx:219-260`.

3. CLI install flow: the CLI registers the `add` command in `packages/shadcn/src/index.ts:32-45`; `add` parses options and loads env files in `packages/shadcn/src/commands/add.ts:63-73`; it fetches registry items in `packages/shadcn/src/commands/add.ts:96-105`; `addComponents` resolves the registry tree and validates file targets in `packages/shadcn/src/utils/add-components.ts:89-107`; it writes dependencies, Tailwind config, env vars, fonts, files, and CSS in `packages/shadcn/src/utils/add-components.ts:116-155`.

## Pre-Reading Checklist

1. Can I explain why this is a monorepo using `package.json:7-10` and `CONTRIBUTING.md:9-15`?
2. Can I name the website workspace from `apps/v4/package.json:1-14`?
3. Can I name the CLI workspace from `packages/shadcn/package.json:1-44`?
4. Can I point to the root layout providers in `apps/v4/app/layout.tsx:98-113`?
5. Can I point to the docs content directory in `apps/v4/source.config.ts:26-39`?
6. Can I point to a route handler in `apps/v4/app/(create)/init/route.ts:14-66`?
7. Can I point to a custom hook in `apps/v4/hooks/use-search-registry.ts:31-71`?
8. Can I point to a Zod schema that becomes a TypeScript type in `packages/shadcn/src/registry/schema.ts:179-207`?
9. Can I point to cache behavior in `packages/shadcn/src/registry/fetcher.ts:24-47`?
10. Can I point to tests in `apps/v4/app/(create)/init/route.test.ts:26-61` and `packages/shadcn/src/registry/api.test.ts:1499-1617`?

## Red Flags Checklist

1. A registry item writes outside the project root: check `validateFilesTarget` in `packages/shadcn/src/utils/add-components.ts:447-462`.
2. A route accepts query params without schema validation: compare against `parseDesignSystemConfig` in `apps/v4/app/(create)/init/parse-config.ts:9-53`.
3. A docs page component is used in MDX but not registered: compare `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:15` with registration in `apps/v4/mdx-components.tsx:443-459`.
4. URL state changes lose unrelated params: inspect the URL setter pattern in `apps/v4/app/(app)/create/lib/search-params.ts:262-307`.
5. Client code reads browser APIs before mount: compare hydration guards in `apps/v4/hooks/use-search-registry.ts:31-45` and `apps/v4/hooks/use-colors.ts:17-28`.
6. Network fetches ignore HTTP status and parse failures: compare error mapping in `packages/shadcn/src/registry/fetcher.ts:67-128`.
7. Registry dependencies install after dependents: compare dependency ordering in `packages/shadcn/src/registry/resolver.ts:278-302`.
8. Generated registry output is changed without source changes: source registry files are read in `apps/v4/lib/registry.ts:125-188`, while public JSON is generated by scripts referenced in `apps/v4/package.json:12-15`.
9. A new visual option is added to UI but not schema/query parsing: compare config schema in `apps/v4/registry/config.ts:92-171` with query parser in `apps/v4/app/(app)/create/lib/search-params.ts:43-97`.
10. A CLI change lacks Vitest coverage: test tooling is described in `CONTRIBUTING.md:185-193` and package tests live beside registry/utility code, for example `packages/shadcn/src/registry/fetcher.test.ts`.

