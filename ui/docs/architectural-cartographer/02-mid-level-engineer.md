# Mid-Level Engineer Guide

## Full-Stack Architecture Diagram

```text
Developer/User Browser
  |
  | Next.js App Router pages/layouts
  v
apps/v4/app/layout.tsx:69-117
  |
  +--> Docs shell: apps/v4/app/(app)/docs/layout.tsx:5-25
  |      |
  |      +--> Docs route: apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156
  |             |
  |             +--> Fumadocs source: apps/v4/source.config.ts:26-39, apps/v4/lib/source.ts:1-7
  |             |
  |             +--> MDX components: apps/v4/mdx-components.tsx:443-459
  |                    |
  |                    +--> Registry Directory UI: apps/v4/components/directory-list.tsx:162-321
  |                           |
  |                           +--> URL/search hook: apps/v4/hooks/use-search-registry.ts:31-71
  |                           |
  |                           +--> Static directory JSON: apps/v4/hooks/use-search-registry.ts:3-6
  |
  +--> API routes
         |
         +--> /api/search: apps/v4/app/api/search/route.ts:1-5
         +--> /init: apps/v4/app/(create)/init/route.ts:14-66
         +--> /init/v0: apps/v4/app/(create)/init/v0/route.ts:9-44

CLI User Terminal
  |
  v
packages/shadcn/src/index.ts:22-52
  |
  +--> add command: packages/shadcn/src/commands/add.ts:46-316
         |
         +--> registry API: packages/shadcn/src/registry/api.ts:94-119
         |
         +--> resolver: packages/shadcn/src/registry/resolver.ts:124-363
         |
         +--> installer: packages/shadcn/src/utils/add-components.ts:34-160
```

## TypeScript Type System Deep Dive

The repo uses Zod when runtime input must be trusted. CLI options are parsed with `addOptionsSchema.parse` in `packages/shadcn/src/commands/add.ts:33-69`, design-system query params are parsed with `designSystemConfigSchema.safeParse` in `apps/v4/app/(create)/init/parse-config.ts:47-53`, and registry items are parsed with `registryItemSchema.safeParse` before `/init` returns JSON in `apps/v4/app/(create)/init/route.ts:34-56`.

The registry item model uses discriminated unions. The schema allows different required fields for `registry:base`, `registry:font`, and other registry item types in `packages/shadcn/src/registry/schema.ts:178-191`, then exports inferred types in `packages/shadcn/src/registry/schema.ts:193-207`.

The create-page search params turn finite domain arrays into typed URL parsers. The parser constrains `base`, `iconLibrary`, `style`, `theme`, `chartColor`, `font`, `baseColor`, menu choices, radius, and template in `apps/v4/app/(app)/create/lib/search-params.ts:43-97`, then exports `DesignSystemSearchParams` in `apps/v4/app/(app)/create/lib/search-params.ts:143-145`.

Annotated contract example from `packages/shadcn/src/registry/schema.ts:100-114`:

```ts
export const registryItemFileSchema = z.discriminatedUnion("type", [
  z.object({
    path: z.string(),
    content: z.string().optional(),
    type: z.enum(["registry:file", "registry:page"]),
    target: z.string(),
    // For arbitrary files/pages, target is required because inference would be risky.
  }),
  z.object({
    path: z.string(),
    content: z.string().optional(),
    type: registryItemTypeSchema.exclude(["registry:file", "registry:page"]),
    target: z.string().optional(),
    // UI/hooks/lib files can infer targets from config aliases and item type.
  }),
])
```

## State Management Deep Dive: Registry Directory Search

The important state is `query` plus `page`. `useSearchRegistry` stores both in URL query params through Nuqs in `apps/v4/hooks/use-search-registry.ts:31-42`, hides those values until hydration using `useMounted` in `apps/v4/hooks/use-search-registry.ts:31-45`, filters static registry data in `apps/v4/hooks/use-search-registry.ts:25-29`, clamps invalid pages in `apps/v4/hooks/use-search-registry.ts:47-56`, and resets page when the query changes in `apps/v4/hooks/use-search-registry.ts:61-64`.

Annotated flow from `apps/v4/hooks/use-search-registry.ts:31-71`:

```ts
export function useSearchRegistry() {
  const mounted = useMounted()
  // URL state waits for hydration so server/client render do not disagree.

  const [query, setQuery] = useQueryState("q", {
    defaultValue: "",
    limitUrlUpdates: debounce(250),
  })
  // Typing search updates ?q=, but debounced to avoid noisy URL writes.

  const [page, setPage] = useQueryState("page", {
    ...parseAsInteger,
    defaultValue: 1,
    history: "push",
  })
  // Pagination uses history push so browser back can move through pages.

  const registries = searchDirectory(currentQuery)
  const totalPages = Math.ceil(registries.length / PAGE_SIZE)
  const currentPage = Math.max(1, Math.min(currentPageValue, totalPages))
  // Page clamping prevents ?page=999 from producing an empty list.

  return {
    setQuery: (value: string | null) => {
      setQuery(value)
      setPage(null)
      // Search changes invalidate the old page number.
    },
  }
}
```

## API Contract Map

`GET /api/search` is produced by Fumadocs from the same docs source as the docs pages in `apps/v4/app/api/search/route.ts:1-5`.

`GET /init` accepts design-system query params, validates them, optionally narrows output using `only`, validates the built registry base against `registryItemSchema`, and returns JSON in `apps/v4/app/(create)/init/route.ts:14-66`.

`GET /init/v0` accepts the same parsed design-system config, defers analytics with `after`, builds a v0 registry payload, and returns JSON in `apps/v4/app/(create)/init/v0/route.ts:9-44`.

The CLI registry API exposes `getRegistryItems` and `resolveRegistryItems`, clears registry context before top-level calls, and delegates to resolver functions in `packages/shadcn/src/registry/api.ts:94-119`.

The network fetcher sends `Accept: application/vnd.shadcn.v1+json, application/json;q=0.9` and `User-Agent: shadcn`, applies registry headers, handles proxy config, maps common HTTP failures, and returns parsed JSON in `packages/shadcn/src/registry/fetcher.ts:20-128`.

## Component Interaction Map

`DirectoryList` is the stateful parent for the Registry Directory UI. It imports `useSearchRegistry`, `DirectoryAddButton`, `Button`, item primitives, pagination primitives, skeletons, and `SearchDirectory` in `apps/v4/components/directory-list.tsx:3-37`.

`SearchDirectory` is intentionally small. It receives `query`, `registriesCount`, and `setQuery` props in `apps/v4/components/directory-search.tsx:13-21`; it never imports registry data or URL state.

`DirectoryAddProvider` supplies open/close behavior for add actions, and `DirectoryList` wraps all directory UI in it in `apps/v4/components/directory-list.tsx:207-320`.

`DirectoryPaginationLink`, `DirectoryPaginationPrevious`, and `DirectoryPaginationNext` are local helper components inside the list file, which keeps pagination styling close to the feature in `apps/v4/components/directory-list.tsx:98-160`.

## Full-Stack Feature Trace: Registry Directory Search

1. Navigation exposes "Directory" at `/docs/directory` in `apps/v4/lib/config.ts:11-36`.
2. The docs source maps MDX files into `/docs` via `apps/v4/source.config.ts:26-39` and `apps/v4/lib/source.ts:1-7`.
3. The docs route resolves the slug and renders MDX in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156`.
4. The directory MDX page mounts `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:1-15`.
5. MDX knows that component because `DirectoryList` is imported and mapped in `apps/v4/mdx-components.tsx:16-17` and `apps/v4/mdx-components.tsx:443-459`.
6. `DirectoryList` calls `useSearchRegistry` in `apps/v4/components/directory-list.tsx:162-173`.
7. `useSearchRegistry` imports `registry/directory.json`, normalizes name/description/query text, and filters data in `apps/v4/hooks/use-search-registry.ts:3-29`.
8. The hook returns `paginatedRegistries`, `registries`, `query`, `page`, `totalPages`, `setPage`, and `setQuery` in `apps/v4/hooks/use-search-registry.ts:58-70`.
9. The UI renders filtered count and list items in `apps/v4/components/directory-list.tsx:214-260`.
10. Pagination clicks call `setPage(targetPage)` while preserving hrefs in `apps/v4/components/directory-list.tsx:174-205` and `apps/v4/components/directory-list.tsx:262-315`.

This trace has no database step because registry directory data is a checked-in JSON import in `apps/v4/hooks/use-search-registry.ts:3-6`.

## Full-Stack Feature Trace: CLI Add Registry Item

1. The CLI registers the `add` command in `packages/shadcn/src/index.ts:32-45`.
2. The command schema validates `components`, `yes`, `overwrite`, `cwd`, `all`, `path`, `silent`, `dryRun`, `diff`, and `view` in `packages/shadcn/src/commands/add.ts:33-44`.
3. The action resolves `cwd`, loads env files, and prepares config in `packages/shadcn/src/commands/add.ts:63-83`.
4. If components include a new namespace, `ensureRegistriesInConfig` can update config before fetching in `packages/shadcn/src/commands/add.ts:85-94`.
5. The first registry item is fetched to inspect its type in `packages/shadcn/src/commands/add.ts:96-107`.
6. Preflight may prompt for init or create a project in `packages/shadcn/src/commands/add.ts:157-265`.
7. `addComponents` resolves workspace/project mode in `packages/shadcn/src/utils/add-components.ts:34-71`.
8. Project install resolves the registry tree and validates file targets in `packages/shadcn/src/utils/add-components.ts:89-107`.
9. The installer updates dependencies, Tailwind config, env vars, fonts, files, and CSS in `packages/shadcn/src/utils/add-components.ts:116-155`.
10. The resolver fetches direct items and dependencies, topologically sorts dependencies before dependents, merges tailwind/css/env/docs/files/fonts, and returns one parsed tree in `packages/shadcn/src/registry/resolver.ts:124-363`.

## Diff Reading Exercise

Hypothetical change: "Add `author` display to each Registry Directory row."

Read the diff like this:

1. Check data contract first. `registryItemCommonSchema` already has `author` for registry items in `packages/shadcn/src/registry/schema.ts:157-176`, but directory rows come from `apps/v4/registry/directory.json` through `apps/v4/hooks/use-search-registry.ts:3-6`; confirm `directory.json` entries actually include an author field before rendering one.
2. Check filtering. `finderFn` currently searches `name` and `description` only in `apps/v4/hooks/use-search-registry.ts:11-23`; if author should be searchable, the diff must update that function.
3. Check rendering. Directory rows render title/description/actions in `apps/v4/components/directory-list.tsx:219-260`; author display belongs near `ItemDescription`, not inside the add button.
4. Check skeleton. The loading skeleton mirrors row shape in `apps/v4/components/directory-list.tsx:323-351`; new visible metadata may need a matching skeleton line.
5. Check docs. Directory page explains the directory in `apps/v4/content/docs/(root)/directory.mdx:1-19`; if author changes user understanding, docs may need a small update.

Strong review comment example: "This displays `registry.author` but the hook's type is inferred from `directory.json` in `apps/v4/hooks/use-search-registry.ts:3-11`; please confirm the JSON schema/source guarantees author on every directory item or render it conditionally."

## Non-Obvious Architectural Patterns

MDX-to-component bridging is a core pattern. The docs page can render live React widgets because `mdxComponents` maps component names to implementations in `apps/v4/mdx-components.tsx:443-459`.

URL state is a product pattern. Registry search uses `useQueryState` in `apps/v4/hooks/use-search-registry.ts:31-42`, while the create tool uses a larger parser/serializer around `useQueryStates` in `apps/v4/app/(app)/create/lib/search-params.ts:135-145` and `apps/v4/app/(app)/create/lib/search-params.ts:241-312`.

Runtime schema validation is a boundary pattern. Query params are validated before route output in `apps/v4/app/(create)/init/parse-config.ts:47-53`, registry outputs are parsed before response in `apps/v4/app/(create)/init/route.ts:34-56`, and CLI registry data is parsed after fetch in `packages/shadcn/src/registry/resolver.ts:79-104`.

Installer mutation order is intentional. `addProjectComponents` updates dependencies, Tailwind config, env vars, fonts, files, then CSS, and the comment says CSS is last so watchers rebuild after component files/dependencies are in place in `packages/shadcn/src/utils/add-components.ts:116-155`.

## Mid-Level Socratic Checkpoint

1. What makes Registry Directory search shareable by URL?
2. Why does `useSearchRegistry` wait for `mounted`?
3. What is the difference between `getRegistryItems` and `resolveRegistryItems`?
4. Where does the CLI map HTTP 401/403/404/410 into domain errors?
5. Where does the installer prevent unsafe file paths?
6. Why does CSS write last during install?
7. How does the create route prove its JSON response matches the CLI registry contract?
8. Which layer would you change to make author searchable in Registry Directory?

## How To Self-Grade

A strong answer cites URL state in `apps/v4/hooks/use-search-registry.ts:31-42`, hydration guard in `apps/v4/hooks/use-search-registry.ts:44-45`, and page reset in `apps/v4/hooks/use-search-registry.ts:61-64`.

A strong answer distinguishes direct fetching from dependency resolution using `packages/shadcn/src/registry/api.ts:94-119` and `packages/shadcn/src/registry/resolver.ts:124-363`.

A strong answer identifies network boundary behavior in `packages/shadcn/src/registry/fetcher.ts:67-128`, target validation in `packages/shadcn/src/utils/add-components.ts:447-462`, and CSS-last install order in `packages/shadcn/src/utils/add-components.ts:142-155`.

