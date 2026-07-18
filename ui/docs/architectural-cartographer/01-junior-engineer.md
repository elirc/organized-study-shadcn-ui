# Junior Engineer Guide

## Setup And Run

Use Node `v20.5.1` because `.nvmrc:1-1` declares that version. Use pnpm because the root package declares `packageManager: pnpm@9.0.6` in `package.json:62-62` and the contributing guide says the repo uses pnpm workspaces in `CONTRIBUTING.md:11-15`.

Install dependencies with `pnpm install`; this is the documented install step in `CONTRIBUTING.md:67-71`.

Run the website with `pnpm --filter=v4 dev`; this is documented in `CONTRIBUTING.md:79-83` and maps to `next dev --turbopack --port 4000` in `apps/v4/package.json:5-14`.

Run the CLI package watcher with `pnpm --filter=shadcn dev`; this is documented in `CONTRIBUTING.md:85-89` and maps to `tsup --watch` in `packages/shadcn/package.json:39-44`.

Run local CLI testing by starting `pnpm dev` and then running `pnpm shadcn`; this workflow is documented in `CONTRIBUTING.md:91-113`.

Environment setup is minimal for the website: `apps/v4/.env.example:1-2` declares `NEXT_PUBLIC_V0_URL=https://v0.dev` and `NEXT_PUBLIC_APP_URL=http://localhost:4000`. Build-time env variables such as `NEXT_PUBLIC_APP_URL`, registry URLs, Upstash Redis values, and v0 settings are listed in `turbo.json:5-20`. No seed script exists for a first-party database; example task data is static JSON under `apps/v4/app/(app)/examples/tasks/data/tasks.json`, and the page comment says it simulates a database read in `apps/v4/app/(app)/examples/tasks/page.tsx:17`.

## Folder Orientation

`apps/v4/app` contains Next.js App Router routes and layouts, matching the contribution guide table in `CONTRIBUTING.md:35-41`.

`apps/v4/components` contains reusable website React components, matching `CONTRIBUTING.md:35-41`.

`apps/v4/content` contains MDX docs content, matching `CONTRIBUTING.md:35-41` and the Fumadocs config in `apps/v4/source.config.ts:26-39`.

`apps/v4/registry` contains source registry components, bases, styles, fonts, and config used to generate registry output; the contributor guide calls it the registry source in `CONTRIBUTING.md:125-143`.

`packages/shadcn/src/commands` contains CLI commands registered by `packages/shadcn/src/index.ts:32-45`.

`packages/shadcn/src/registry` contains registry fetching, parsing, schema, resolution, errors, and tests; the `add` command imports registry APIs from `packages/shadcn/src/commands/add.ts:9-13`.

`packages/shadcn/src/utils` contains installation and transformation utilities; `addComponents` imports updater utilities from `packages/shadcn/src/utils/add-components.ts:23-31`.

## One Level Deeper: Important Frontend Folders

`apps/v4/app/(app)/docs` owns docs routing. The layout adds `DocsSidebar` and `SidebarProvider` in `apps/v4/app/(app)/docs/layout.tsx:1-25`, while the page reads docs data and renders MDX in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156`.

`apps/v4/components` owns website widgets. The Registry Directory list composes search, items, add buttons, and pagination in `apps/v4/components/directory-list.tsx:162-321`.

`apps/v4/hooks` owns browser/client state helpers. `useLayout` stores layout in localStorage and applies document classes in `apps/v4/hooks/use-layout.tsx:43-153`, while `useSearchRegistry` stores query/page state in the URL in `apps/v4/hooks/use-search-registry.ts:31-71`.

## One Level Deeper: Important Backend/CLI Folders

`apps/v4/app/(create)/init` owns a public JSON route for design-system registry base generation. It parses URL params, builds a registry base, validates it with `registryItemSchema`, optionally tracks analytics, and returns JSON in `apps/v4/app/(create)/init/route.ts:14-66`.

`packages/shadcn/src/registry` owns remote registry contracts. It validates config and item shapes in `packages/shadcn/src/registry/schema.ts:6-207`, fetches remote/local registry JSON in `packages/shadcn/src/registry/fetcher.ts:30-167`, and resolves dependencies into one install tree in `packages/shadcn/src/registry/resolver.ts:124-363`.

`packages/shadcn/src/utils/updaters` owns project mutation. `addComponents` calls dependency, Tailwind, env var, font, file, and CSS updaters in `packages/shadcn/src/utils/add-components.ts:116-155`.

## Frontend Entry Point Walkthrough

Source: `apps/v4/app/layout.tsx:69-117`

```tsx
export default function RootLayout({ children }: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en" suppressHydrationWarning className={fontVariables}>
      {/* The html class receives generated font variables from apps/v4/lib/fonts.ts:5-6. */}
      <head>
        <script dangerouslySetInnerHTML={{ __html: `...` }} />
        {/* The inline script in lines 77-90 sets theme/layout early to reduce visual flicker. */}
        <meta name="theme-color" content={META_THEME_COLORS.light} />
      </head>
      <body className={cn("group/body overscroll-none antialiased ...")}>
        <ThemeProvider>
          {/* next-themes owns dark/light/system behavior; see provider import in lines 11-14. */}
          <LayoutProvider>
            {/* use-layout stores fixed/full layout in localStorage; see apps/v4/hooks/use-layout.tsx:43-153. */}
            <ActiveThemeProvider>
              {/* active-theme writes theme-* classes to body; see apps/v4/components/active-theme.tsx:20-48. */}
              <NuqsAdapter>
                {/* Nuqs makes hooks like useQueryState work in App Router; use-search-registry uses it in lines 33-42. */}
                <BaseTooltipProvider delay={0}>
                  <RadixTooltipProvider delayDuration={0}>
                    {children}
                    <Toaster position="top-center" />
                  </RadixTooltipProvider>
                </BaseTooltipProvider>
              </NuqsAdapter>
              <TailwindIndicator />
              <Analytics />
            </ActiveThemeProvider>
          </LayoutProvider>
        </ThemeProvider>
      </body>
    </html>
  )
}
```

## Backend/CLI Entry Point Walkthrough

Source: `packages/shadcn/src/index.ts:22-52`

```ts
async function main() {
  const program = new Command()
    .name("shadcn")
    // Commander owns argv parsing; the CLI name and description are set here.
    .description("build your component library")
    .version(packageJson.version || "1.0.0", "-v, --version", "display the version number")

  program
    .addCommand(init)
    .addCommand(apply)
    .addCommand(add)
    // The add command is the install workflow; see packages/shadcn/src/commands/add.ts:46-316.
    .addCommand(diff)
    .addCommand(docs)
    .addCommand(view)
    .addCommand(search)
    .addCommand(migrate)
    .addCommand(info)
    .addCommand(build)
    .addCommand(mcp)
    .addCommand(preset)
    .addCommand(registry)

  program.parse()
}

main()

export * from "./registry/api"
// The package also exports registry APIs for programmatic use.
```

## TypeScript Orientation

The app uses plain object types for component props, for example `SearchDirectory` declares `query`, `registriesCount`, and `setQuery` directly in `apps/v4/components/directory-search.tsx:13-21`.

The app uses union literal types for constrained state, for example `type Layout = "fixed" | "full"` in `apps/v4/hooks/use-layout.tsx:5-20`.

The CLI uses Zod schemas as runtime and compile-time contracts. `addOptionsSchema` validates CLI options in `packages/shadcn/src/commands/add.ts:33-44`, and registry schema types are inferred with `z.infer` and exported as `RegistryItem`, `RegistryBaseItem`, and `RegistryFontItem` in `packages/shadcn/src/registry/schema.ts:179-199`.

The registry config uses discriminated unions so file requirements depend on file type. `registryItemFileSchema` requires `target` for `registry:file` and `registry:page`, but makes `target` optional for other registry item file types in `packages/shadcn/src/registry/schema.ts:100-114`.

## React Component Anatomy 1: Simple Search Input

Source: `apps/v4/components/directory-search.tsx:13-57`

```tsx
export function SearchDirectory({ query, registriesCount, setQuery }: {
  query: string
  registriesCount: number
  setQuery: (value: string | null) => void
}) {
  return (
    <Field>
      <InputGroup>
        <InputGroupAddon>
          <Search />
          {/* Icon is presentational; the real controlled value is below. */}
        </InputGroupAddon>
        <InputGroupInput
          placeholder="Search"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          // This is controlled input: parent hook owns query state.
        />
        <InputGroupAddon align="inline-end">
          <span>{registriesCount} {registriesCount === 1 ? "registry" : "registries"}</span>
          {/* Count comes from filtered data, not from raw directory length. */}
        </InputGroupAddon>
        <InputGroupButton onClick={() => setQuery(null)}>
          <X />
          {/* Clearing to null lets the hook remove/reset query state. */}
        </InputGroupButton>
      </InputGroup>
    </Field>
  )
}
```

## React Component Anatomy 2: Complex Directory List

Source: `apps/v4/components/directory-list.tsx:162-321`

```tsx
export function DirectoryList() {
  const pathname = usePathname()
  // The list needs the current path so page links preserve /docs/directory.

  const { isLoading, paginatedRegistries, page, query, registries, totalPages, setPage, setQuery } =
    useSearchRegistry()
  // useSearchRegistry owns filtering, URL query state, pagination, and hydration safety.

  const previousHref = page > 1 ? getPageHref(pathname, query, page - 1) : undefined
  const nextHref = page < totalPages ? getPageHref(pathname, query, page + 1) : undefined
  // Links still have real hrefs, so browser affordances and shareable URLs work.

  const handlePageChange = React.useCallback((event, targetPage, disabled = false) => {
    if (event.defaultPrevented || event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) {
      return
      // Modified clicks keep normal browser behavior.
    }
    if (disabled || targetPage === page) {
      event.preventDefault()
      return
    }
    event.preventDefault()
    void setPage(targetPage)
    // Normal left-clicks update Nuqs URL state instead of full navigation.
  }, [page, setPage])

  return (
    <DirectoryAddProvider>
      {isLoading ? <DirectoryListSkeleton /> : (
        <>
          <SearchDirectory query={query} registriesCount={registries.length} setQuery={setQuery} />
          {/* Search receives filtered count and setter, not raw registry data. */}
          {paginatedRegistries.map((registry) => (
            <Item key={registry.name}>
              <ItemMedia dangerouslySetInnerHTML={{ __html: registry.logo }} />
              {/* Directory logos are stored as SVG strings in registry/directory.json. */}
              <DirectoryAddButton registry={registry} />
            </Item>
          ))}
        </>
      )}
    </DirectoryAddProvider>
  )
}
```

## React Component Anatomy 3: Theme Selector

Source: `apps/v4/components/theme-selector.tsx:19-64`

```tsx
export function ThemeSelector({ className }: React.ComponentProps<"div">) {
  const { activeTheme, setActiveTheme } = useThemeConfig()
  // The component depends on ActiveThemeProvider from apps/v4/components/active-theme.tsx:20-48.

  const value = activeTheme === "default" ? "neutral" : activeTheme
  // UI label normalizes the internal default theme to the visible neutral option.

  const items = THEMES.map((theme) => ({ label: theme.label, value: theme.name }))
  // Options come from the registry theme catalog, not hard-coded JSX.

  return (
    <Select items={items} value={value} onValueChange={(value) => value && setActiveTheme(value)}>
      {/* Select writes back to context, which writes body theme classes in active-theme.tsx:31-41. */}
      {items.map((item) => (
        <SelectItem key={item.value} value={item.value}>
          {item.label}
        </SelectItem>
      ))}
    </Select>
  )
}
```

## Backend Route Anatomy 1: Search Route

Source: `apps/v4/app/api/search/route.ts:1-5`

```ts
import { createFromSource } from "fumadocs-core/search/server"
import { source } from "@/lib/source"

export const { GET } = createFromSource(source)
// The route delegates GET creation to Fumadocs using the same docs source
// configured in apps/v4/lib/source.ts:1-7.
```

## Backend Route Anatomy 2: Create Init Route

Source: `apps/v4/app/(create)/init/route.ts:14-66`

```ts
export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams
    const result = parseDesignSystemConfig(searchParams)
    // URLSearchParams become a typed DesignSystemConfig via parse-config.ts:9-53.

    if (!result.success) {
      return NextResponse.json({ error: result.error }, { status: 400 })
      // Bad user input returns a 400, not a thrown 500.
    }

    const registryBase = onlyResult.parts
      ? buildPartialRegistryBase(result.data, onlyResult.parts)
      : buildRegistryBase(result.data)
    // Query param `only` decides whether the route returns full or partial registry base.

    const parseResult = registryItemSchema.safeParse(registryBase)
    // The response is validated against the same registry item contract the CLI consumes.

    return NextResponse.json(parseResult.data)
  } catch (error) {
    return NextResponse.json({ error: error instanceof Error ? error.message : "An unknown error occurred" }, { status: 500 })
  }
}
```

## Backend Route Anatomy 3: RSS Route

Source: `apps/v4/app/rss.xml/route.ts:1-39`

```ts
export async function GET() {
  const posts = source.getPages().filter((page) => page.slugs[0] === "changelog")
  // RSS is derived from docs source pages, not a database table.

  const xml = `<?xml version="1.0" encoding="UTF-8" ?>...`
  // The route constructs XML directly from changelog page metadata.

  return new NextResponse(xml, {
    headers: { "Content-Type": "application/xml" },
  })
  // Response type is explicit so feed readers treat the route as XML.
}
```

## Domain Glossary

`Registry`: a named collection of installable items with a homepage and items, defined by `registrySchema` in `packages/shadcn/src/registry/schema.ts:201-207`.

`Registry item`: an installable unit such as UI, hook, lib, block, page, theme, style, base, or font, constrained by `registryItemTypeSchema` in `packages/shadcn/src/registry/schema.ts:81-98`.

`Registry file`: a file inside a registry item; `registry:file` and `registry:page` require explicit targets while other file types may infer targets in `packages/shadcn/src/registry/schema.ts:100-114`.

`Registry Directory`: the public docs page that lists community registries and starts with `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:1-15`.

`Base`: a lower-level component implementation family such as Radix or Base UI; base options are exported from `apps/v4/registry/config.ts:18-24`.

`Style`: a named visual system layered onto a base; style names become strings like `${base}-${style}` in `apps/v4/app/(app)/create/lib/v0.ts:176-178`.

`Preset`: a saved design-system configuration; preset types and default values are defined in `apps/v4/registry/config.ts:191-260`.

`Design system config`: the create-page configuration object for base, style, icon library, base color, theme, chart color, font, radius, template, RTL, and pointer behavior in `apps/v4/registry/config.ts:92-171`.

`MDX`: docs content that can render React components; the directory page uses JSX components directly in `apps/v4/content/docs/(root)/directory.mdx:8-15`.

`Nuqs`: URL state library used by search/pagination and create-page params; `useSearchRegistry` uses `useQueryState` in `apps/v4/hooks/use-search-registry.ts:31-42`, and create uses `useQueryStates` in `apps/v4/app/(app)/create/lib/search-params.ts:241-312`.

`Auth`: not a first-party app login system here; registry authentication is a documented external registry capability in `apps/v4/content/docs/registry/authentication.mdx:3-6`.

`Database`: not a first-party persistence layer here; docs and registry data are file/static driven through `apps/v4/source.config.ts:26-39`, `apps/v4/hooks/use-search-registry.ts:3-6`, and `apps/v4/lib/registry.ts:125-188`.

## Junior Socratic Checkpoint

1. Which file proves this repo is a monorepo?
2. Which file starts the website and which file starts the CLI?
3. How does an MDX docs page render a React component?
4. Where is Registry Directory search state stored?
5. Why does `SearchDirectory` receive `setQuery` as a prop?
6. What protects registry installation from unsafe file targets?
7. What is missing if someone asks "where is auth or the database?"

## How To Self-Grade

A strong answer cites `package.json:7-10`, `apps/v4/app/layout.tsx:69-117`, and `packages/shadcn/src/index.ts:22-52` for repo/app/CLI entry points.

A strong answer explains MDX rendering using `apps/v4/content/docs/(root)/directory.mdx:15`, `apps/v4/mdx-components.tsx:443-459`, and `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:144-156`.

A strong answer explains URL state with `apps/v4/hooks/use-search-registry.ts:31-71` and describes page reset on query changes from `apps/v4/hooks/use-search-registry.ts:61-64`.

A strong answer names absence carefully: no first-party DB/ORM is present in the core app paths; static/content data comes from MDX, JSON, and registry files in `apps/v4/source.config.ts:26-39`, `apps/v4/hooks/use-search-registry.ts:3-6`, and `apps/v4/lib/registry.ts:125-188`.

