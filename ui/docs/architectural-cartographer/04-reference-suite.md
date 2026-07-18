# Reference Suite

## Doc 1: Junior Onboarding Guide

Start by proving the repo shape: root workspaces are declared in `package.json:7-10`, workspace patterns are repeated in `pnpm-workspace.yaml:1-5`, and `CONTRIBUTING.md:17-41` identifies `apps/v4` as the website and `packages/shadcn` as the CLI package.

Run setup with Node `v20.5.1` from `.nvmrc:1-1`, `pnpm install` from `CONTRIBUTING.md:67-71`, `pnpm --filter=v4 dev` from `CONTRIBUTING.md:79-83`, and `pnpm --filter=shadcn dev` from `CONTRIBUTING.md:85-89`.

Open `apps/v4/app/layout.tsx:69-117` first when reading frontend behavior because every page lives under those providers. Open `packages/shadcn/src/index.ts:22-52` first when reading CLI behavior because every command is registered there.

For first PRs, prefer small changes in one feature path. A safe starter path is Registry Directory UI because the MDX entry is `apps/v4/content/docs/(root)/directory.mdx:1-15`, state is `apps/v4/hooks/use-search-registry.ts:31-71`, and rendering is `apps/v4/components/directory-list.tsx:162-321`.

## Doc 2: Mid-Level Architecture Guide

The website data plane is file/content based. Docs come from `apps/v4/source.config.ts:26-39`, are exposed by `apps/v4/lib/source.ts:1-7`, and render through `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156`.

The interactive state plane is URL/localStorage/context based. Registry Directory uses Nuqs query state in `apps/v4/hooks/use-search-registry.ts:31-42`; create-page state uses typed Nuqs parsers in `apps/v4/app/(app)/create/lib/search-params.ts:43-97` and `apps/v4/app/(app)/create/lib/search-params.ts:241-312`; layout state uses localStorage and document classes in `apps/v4/hooks/use-layout.tsx:43-153`.

The CLI data plane is remote/local registry JSON plus Zod validation. Registry fetches happen in `packages/shadcn/src/registry/fetcher.ts:30-167`, item parsing happens in `packages/shadcn/src/registry/resolver.ts:68-109`, dependency tree merging happens in `packages/shadcn/src/registry/resolver.ts:124-363`, and project mutation happens in `packages/shadcn/src/utils/add-components.ts:34-160`.

There is no first-party database layer to trace. The app's user-visible data comes from MDX, JSON, source registry files, and generated public registry assets as shown in `apps/v4/source.config.ts:26-39`, `apps/v4/hooks/use-search-registry.ts:3-6`, and `apps/v4/lib/registry.ts:125-188`.

## Doc 3: Senior Ownership Guide

Own the registry as a supply-chain surface. The docs warn that community registries are third-party code in `apps/v4/content/docs/(root)/directory.mdx:8-13`, the CLI accepts remote URLs and namespaced items in `packages/shadcn/src/registry/resolver.ts:68-109`, and installer safety depends on `validateFilesTarget` in `packages/shadcn/src/utils/add-components.ts:447-462`.

Own build/generated artifact discipline. Contributors are told to update every style and run `pnpm registry:build` in `CONTRIBUTING.md:138-143`, while `apps/v4/package.json:12-15` defines registry build/capture scripts.

Own route input validation. The create route handles invalid config with a 400 in `apps/v4/app/(create)/init/route.ts:14-25`; keep that behavior for new query-driven routes.

Own cache correctness. Website registry cache is an LRU with five-minute TTL in `apps/v4/lib/registry.ts:13-19`, while CLI fetch cache is a module `Map` of promises in `packages/shadcn/src/registry/fetcher.ts:24-47`.

## Doc 4: Code Review Guide

First, identify the layer. If the diff touches `apps/v4/content/docs`, inspect MDX and component registration through `apps/v4/mdx-components.tsx:443-459`. If it touches `packages/shadcn/src/registry`, inspect schema validation in `packages/shadcn/src/registry/schema.ts:6-207` and resolver/fetcher behavior in `packages/shadcn/src/registry/resolver.ts:124-363` and `packages/shadcn/src/registry/fetcher.ts:30-132`.

Second, check data contracts. Query params should look like `parseDesignSystemConfig` in `apps/v4/app/(create)/init/parse-config.ts:9-53`; registry JSON should be parsed like `registryItemSchema.parse` in `packages/shadcn/src/registry/resolver.ts:79-104`.

Third, check state ownership. Presentational components should resemble `SearchDirectory`, which receives props and callbacks in `apps/v4/components/directory-search.tsx:13-57`; stateful hooks should resemble `useSearchRegistry` in `apps/v4/hooks/use-search-registry.ts:31-71`.

Fourth, check mutations. CLI installs must preserve the order in `packages/shadcn/src/utils/add-components.ts:116-155` and keep target validation from `packages/shadcn/src/utils/add-components.ts:447-462`.

## Doc 5: Debugging Guide

For docs page bugs, trace from route to content: `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-87` gets the page, `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:144-156` renders MDX, and `apps/v4/mdx-components.tsx:443-459` provides component names.

For Registry Directory bugs, trace URL state first: `apps/v4/hooks/use-search-registry.ts:31-42` reads query/page, `apps/v4/hooks/use-search-registry.ts:47-56` filters/clamps, and `apps/v4/components/directory-list.tsx:214-315` renders search/list/pagination.

For `/init` bugs, trace query parsing before builders: `apps/v4/app/(create)/init/route.ts:14-25` handles parsing errors, `apps/v4/app/(create)/init/parse-config.ts:9-53` turns URL params into typed config, and `apps/v4/app/(create)/init/route.ts:34-56` validates the output item.

For CLI install bugs, trace command -> registry -> resolver -> installer: `packages/shadcn/src/commands/add.ts:63-105`, `packages/shadcn/src/registry/api.ts:94-119`, `packages/shadcn/src/registry/resolver.ts:124-363`, and `packages/shadcn/src/utils/add-components.ts:89-155`.

## Doc 6: Change Playbook

To add a docs-only page, add MDX under `apps/v4/content/docs` because the docs source points there in `apps/v4/source.config.ts:26-39`; verify the route can find it through `source.getPage` in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-87`.

To add an MDX component, import it into `apps/v4/mdx-components.tsx` near existing imports in `apps/v4/mdx-components.tsx:1-37`, then expose it in the `mdxComponents` object near `apps/v4/mdx-components.tsx:443-459`.

To add a design-system URL option, update the domain schema in `apps/v4/registry/config.ts:92-171`, the URL parser in `apps/v4/app/(app)/create/lib/search-params.ts:43-97`, and any route parsing through `apps/v4/app/(create)/init/parse-config.ts:9-53`.

To add a CLI registry behavior, start at the command in `packages/shadcn/src/commands/add.ts:46-316`, then update registry contracts in `packages/shadcn/src/registry/schema.ts:6-207`, resolver logic in `packages/shadcn/src/registry/resolver.ts:124-363`, and install mutations in `packages/shadcn/src/utils/add-components.ts:34-160`.

## Doc 7: Interview Walkthrough

"This is a pnpm/Turbo monorepo. The root declares `apps/*` and `packages/*` workspaces in `package.json:7-10`, and the contributor docs identify `apps/v4` as the Next.js website and `packages/shadcn` as the CLI in `CONTRIBUTING.md:17-41`."

"The website is content-driven. Fumadocs reads `content/docs` in `apps/v4/source.config.ts:26-39`, exposes it via `apps/v4/lib/source.ts:1-7`, and the catch-all docs route renders `doc.body` through MDX components in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156`."

"The Registry Directory is a representative feature. MDX mounts `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:1-15`, the component uses a URL-backed search hook in `apps/v4/components/directory-list.tsx:162-173`, and the hook filters static registry JSON in `apps/v4/hooks/use-search-registry.ts:3-29`."

"The CLI is a separate product. Commander registers commands in `packages/shadcn/src/index.ts:22-52`, `add` validates options and runs preflight in `packages/shadcn/src/commands/add.ts:33-316`, and registry installs resolve dependencies and write files through `packages/shadcn/src/registry/resolver.ts:124-363` and `packages/shadcn/src/utils/add-components.ts:34-160`."

"The system currently has no first-party database or login layer in the core app. Its persistence is file/static content and browser URL/localStorage state, as shown by `apps/v4/source.config.ts:26-39`, `apps/v4/hooks/use-search-registry.ts:31-71`, and `apps/v4/hooks/use-layout.tsx:43-153`."

