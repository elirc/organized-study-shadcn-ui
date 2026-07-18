# Tier 2: Mid-Level Missions

### Mission 9: State Has a Home and a Reason
**Tier:** Mid-Level  
**Time Estimate:** 40 minutes  
**Goal:** Explain why Registry Directory state lives in a hook and in the URL.

**The Concept:** Search state is a bookmarkable filter on the catalog. If you search for a registry, the URL should remember it like a labeled shelf marker.

**Design Intent Before You Read the Code:** Query and page should be shareable, reload-safe, and owned outside presentational input markup. Poor design would hide search in component state and break links.

**Find It In The Code:** Open `apps/v4/hooks/use-search-registry.ts:31-71` and `apps/v4/components/directory-list.tsx:162-205`.

```ts
// apps/v4/hooks/use-search-registry.ts:33-42
const [query, setQuery] = useQueryState("q", { defaultValue: "", limitUrlUpdates: debounce(250) })
const [page, setPage] = useQueryState("page", { ...parseAsInteger, defaultValue: 1, history: "push" })
// URL owns query/page so the current filtered view is shareable.

// apps/v4/hooks/use-search-registry.ts:61-64
setQuery: (value) => {
  setQuery(value)
  setPage(null)
}
// New search invalidates old pagination.
```

**The Aha Moment:** The hook owns state because multiple UI pieces need the same query/page truth.

**Socratic Checkpoint:**  
1. Why use URL state instead of local `useState`?  
2. Why debounce query URL updates?  
3. Why does page use `history: "push"`?  
4. Why reset page on query change?  
5. Which component consumes this state?

How to self-grade: strong answers cite `apps/v4/hooks/use-search-registry.ts:33-64` and `apps/v4/components/directory-list.tsx:162-205`.

**Connects To:** Mission 10 and Mission 14, because custom hooks and feature traces both depend on state ownership.

### Mission 10: The Custom Hook Ecosystem
**Tier:** Mid-Level  
**Time Estimate:** 45 minutes  
**Goal:** Compare custom hooks by what kind of state they own.

**The Concept:** Hooks are workbenches. Some workbenches handle URL filters, some browser storage, some mounted-state safety, and some clipboard behavior.

**Design Intent Before You Read the Code:** Hooks should isolate browser effects and reusable state. Poor design would scatter localStorage, document class mutation, and URL parsing across many components.

**Find It In The Code:** Open `apps/v4/hooks/use-search-registry.ts:31-71`, `apps/v4/hooks/use-layout.tsx:35-163`, `apps/v4/hooks/use-colors.ts:17-28`, and `apps/v4/components/active-theme.tsx:20-56`.

```tsx
// apps/v4/hooks/use-layout.tsx:95-107
const setLayout = React.useCallback((value) => {
  if (typeof value === "function") {
    setLayoutState((prevLayout) => {
      const newLayout = value(prevLayout)
      saveToLS(storageKey, newLayout)
      return newLayout
    })
  } else {
    setLayoutState(value)
    saveToLS(storageKey, value)
  }
}, [storageKey])
// Layout updates state and persists to localStorage in one abstraction.

// apps/v4/components/active-theme.tsx:31-41
useEffect(() => {
  Array.from(document.body.classList).filter((c) => c.startsWith("theme-")).forEach((c) => document.body.classList.remove(c))
  document.body.classList.add(`theme-${activeTheme}`)
}, [activeTheme])
// Theme context owns body class side effects.
```

**The Aha Moment:** A good hook is not "any reusable function"; it is a chosen home for state plus side effects.

**Socratic Checkpoint:**  
1. Which hook owns URL query state?  
2. Which hook owns layout localStorage?  
3. Which hook prevents hydration mismatch?  
4. Which provider mutates body classes?  
5. What would be duplicated if these hooks did not exist?

How to self-grade: strong answers classify each hook by data source and side effect using the cited line ranges.

**Connects To:** Mission 11, because hooks often hide side effects that deserve careful review.

### Mission 11: Side Effects Are Promises to the System
**Tier:** Mid-Level  
**Time Estimate:** 45 minutes  
**Goal:** Identify browser, analytics, network, and file-system side effects.

**The Concept:** Side effects are doors out of pure code. In a registry system, opening a door can mean changing the URL, writing localStorage, tracking analytics, fetching remote JSON, or writing files.

**Design Intent Before You Read the Code:** Side effects should be explicit and close to boundaries. Poor design would fetch, track, or mutate files from deep inside presentational components.

**Find It In The Code:** Open `apps/v4/hooks/use-layout.tsx:111-137`, `apps/v4/app/(create)/init/v0/route.ts:24-34`, `packages/shadcn/src/registry/fetcher.ts:62-65`, and `packages/shadcn/src/utils/add-components.ts:116-155`.

```ts
// apps/v4/app/(create)/init/v0/route.ts:24-34
after(() => {
  track("create_open_in_v0", { ...result.data, preset: presetCode })
})
const payload = await buildV0Payload(result.data)
return NextResponse.json(payload)
// Analytics is deferred until after the response is sent.

// packages/shadcn/src/registry/fetcher.ts:62-65
const response = await fetch(url, { agent, headers: requestHeaders })
// Network side effect lives at the registry boundary.

// packages/shadcn/src/utils/add-components.ts:135-155
await updateFiles(tree.files, config, ...)
await updateCss(tree.css, config, ...)
// File-system/project mutations happen only after registry resolution and validation.
```

**The Aha Moment:** Side effects define the risk profile of a file.

**Socratic Checkpoint:**  
1. Where does analytics happen?  
2. Where does a network fetch happen?  
3. Where do project files get written?  
4. Where does localStorage layout state get synchronized?  
5. Which side effect is highest risk and why?

How to self-grade: strong answers rank risk: file writes and external registry fetches are higher risk than DOM classes or analytics.

**Connects To:** Mission 13 and Mission 19, because middleware/fetch paths and bug prediction start at side effects.

### Mission 12: The Full API Contract
**Tier:** Mid-Level  
**Time Estimate:** 50 minutes  
**Goal:** Map route handler inputs, validation, output, and errors.

**The Concept:** An API contract is a promise between the showroom and automation. `/init` promises that design-system query params become valid registry JSON.

**Design Intent Before You Read the Code:** Inputs should be parsed, invalid input should return 400, generated output should be validated, and unexpected errors should return 500. Poor design would leak malformed registry items.

**Find It In The Code:** Open `apps/v4/app/(create)/init/parse-config.ts:9-53`, `apps/v4/registry/config.ts:92-171`, and `apps/v4/app/(create)/init/route.ts:14-66`.

```ts
// apps/v4/app/(create)/init/parse-config.ts:29-44
configInput = {
  base: searchParams.get("base"),
  style: searchParams.get("style"),
  iconLibrary: searchParams.get("iconLibrary"),
  baseColor: searchParams.get("baseColor"),
  theme: searchParams.get("theme"),
}
// Raw strings enter from URLSearchParams.

// apps/v4/app/(create)/init/parse-config.ts:47-53
const result = designSystemConfigSchema.safeParse(configInput)
if (!result.success) return { success: false, error: result.error.issues[0].message }
return { success: true, data: result.data }
// Zod turns raw params into a typed config or a clean error.

// apps/v4/app/(create)/init/route.ts:37-56
const parseResult = registryItemSchema.safeParse(registryBase)
return NextResponse.json(parseResult.data)
// Output is checked against the same registry item contract consumed by CLI tooling.
```

**The Aha Moment:** `/init` is both a parser and a contract enforcer.

**Socratic Checkpoint:**  
1. What raw object is built from search params?  
2. Which schema validates it?  
3. What response code handles invalid config?  
4. Which schema validates output?  
5. Why validate generated output?

How to self-grade: strong answers cite all three files and explain input/output validation separately.

**Connects To:** Mission 14, because route contracts are a key leg of an end-to-end trace.

### Mission 13: The Middleware Chain
**Tier:** Mid-Level  
**Time Estimate:** 45 minutes  
**Goal:** Understand boundary layers even though this app has no Next middleware file.

**The Concept:** A middleware chain is every checkpoint a request or command passes through. In this repo, the chain is route parsing, schema validation, analytics deferral, registry fetching, and install validation rather than a single `middleware.ts`.

**Design Intent Before You Read the Code:** The repo should validate before work, map errors close to boundaries, and keep auth concerns explicit. Poor design would let untrusted registry data reach file writes.

**Find It In The Code:** Open `apps/v4/app/(create)/init/route.ts:14-66`, `packages/shadcn/src/registry/fetcher.ts:67-128`, and `packages/shadcn/src/utils/add-components.ts:89-107`.

```ts
// apps/v4/app/(create)/init/route.ts:19-25
if (!result.success) return NextResponse.json({ error: result.error }, { status: 400 })
// Route-level validation checkpoint.

// packages/shadcn/src/registry/fetcher.ts:95-115
if (response.status === 401) throw new RegistryUnauthorizedError(url, messageFromServer)
if (response.status === 404) throw new RegistryNotFoundError(url, messageFromServer)
// Network boundary maps HTTP failures into domain errors.

// packages/shadcn/src/utils/add-components.ts:99-104
validateFilesTarget(tree.files ?? [], config.resolvedPaths.cwd)
// Installer checkpoint blocks unsafe targets before mutation.
```

**The Aha Moment:** Middleware is a pattern of gates, not always a file named `middleware.ts`.

**Socratic Checkpoint:**  
1. Is there a first-party auth middleware in the inspected route path?  
2. Where are bad query params rejected?  
3. Where are HTTP registry errors mapped?  
4. Where are unsafe install targets rejected?  
5. What gate would you add for rate limiting?

How to self-grade: strong answers say no first-party auth middleware was identified in these routes and then cite the existing validation gates.

**Connects To:** Mission 22, because security audit begins by finding boundary gates.

### Mission 14: End-to-End Feature Trace
**Tier:** Mid-Level  
**Time Estimate:** 60 minutes  
**Goal:** Trace Registry Directory from navigation to rendered rows.

**The Concept:** An end-to-end trace is a package tracking number. You follow the feature from route sign to content, component, state, data, and UI update.

**Design Intent Before You Read the Code:** A feature should have a discoverable route, content entry, component registration, state owner, data source, and render path. Poor design would hide one of those steps.

**Find It In The Code:** Open `apps/v4/lib/config.ts:11-36`, `apps/v4/content/docs/(root)/directory.mdx:1-15`, `apps/v4/mdx-components.tsx:16-17`, `apps/v4/mdx-components.tsx:443-459`, `apps/v4/hooks/use-search-registry.ts:3-71`, and `apps/v4/components/directory-list.tsx:162-321`.

```tsx
// apps/v4/content/docs/(root)/directory.mdx:15
<DirectoryList />
// MDX page asks for live React UI.

// apps/v4/mdx-components.tsx:16-17, 443-459
import { DirectoryList } from "@/components/directory-list"
DirectoryList,
// MDX runtime can resolve that tag name.

// apps/v4/components/directory-list.tsx:162-173
const { paginatedRegistries, query, registries, setPage, setQuery } = useSearchRegistry()
// Component asks hook for data and actions.

// apps/v4/components/directory-list.tsx:219-260
{paginatedRegistries.map((registry) => (...))}
// Current page of filtered registries becomes rows.
```

**The Aha Moment:** The feature is full-stack in the Next sense, but its data is static JSON rather than database-backed.

**Socratic Checkpoint:**  
1. Where does navigation point to Directory?  
2. Where is the MDX entry point?  
3. Where is the component registered for MDX?  
4. Where is data filtered?  
5. Where does the UI update when query changes?

How to self-grade: strong answers describe all six steps in order and cite one line range for each.

**Connects To:** Mission 15, because diff review depends on knowing the trace.

### Mission 15: Read the Diff Like an Engineer
**Tier:** Mid-Level  
**Time Estimate:** 45 minutes  
**Goal:** Practice reviewing a realistic change to Registry Directory.

**The Concept:** A diff is not a list of edits; it is a proposed change to a data flow. Review it by walking the flow you traced.

**Design Intent Before You Read the Code:** Changes should update source data, filtering, rendering, loading state, and tests/docs where needed. Poor review catches syntax but misses broken behavior.

**Find It In The Code:** Open `apps/v4/hooks/use-search-registry.ts:8-29`, `apps/v4/components/directory-list.tsx:219-260`, and `apps/v4/components/directory-list.tsx:323-351`.

```ts
// apps/v4/hooks/use-search-registry.ts:15-22
return normalizedName.includes(normalizedQuery) ||
  normalizedDecription.includes(normalizedQuery)
// If a diff adds author display, ask whether author should be searchable here.
```

```tsx
// apps/v4/components/directory-list.tsx:240-244
{registry.description && (
  <ItemDescription>{registry.description}</ItemDescription>
)}
// New metadata should render conditionally like description unless the data source guarantees it.

// apps/v4/components/directory-list.tsx:323-351
function DirectoryListSkeleton() { ... }
// If visible row shape changes, check whether loading skeleton still matches.
```

**The Aha Moment:** Good review follows behavior, not file order.

**Socratic Checkpoint:**  
1. What data source must be checked before rendering a new field?  
2. What filtering function might need updating?  
3. Which UI block renders row metadata?  
4. Which loading state may need changing?  
5. What test would protect the new behavior?

How to self-grade: strong answers cite hook, row render, and skeleton locations.

**Connects To:** Mission 19, because predicting bugs is diff review without the diff.

### Mission 16: Composition Over Inheritance
**Tier:** Mid-Level  
**Time Estimate:** 40 minutes  
**Goal:** Recognize how the UI composes primitives and providers.

**The Concept:** The app builds displays like assembling registry blocks: small primitives combine into larger experiences instead of subclassing behavior.

**Design Intent Before You Read the Code:** Shared UI primitives should compose through props, `asChild`, context providers, and children. Poor design would duplicate large component branches.

**Find It In The Code:** Open `apps/v4/components/directory-list.tsx:17-37`, `apps/v4/components/directory-list.tsx:207-260`, and `apps/v4/app/layout.tsx:98-113`.

```tsx
// apps/v4/components/directory-list.tsx:17-35
import { Button } from "@/styles/base-nova/ui/button"
import { Item, ItemActions, ItemContent, ItemDescription, ItemFooter, ItemGroup, ItemMedia, ItemSeparator, ItemTitle } from "@/styles/base-nova/ui/item"
import { Pagination, PaginationContent, PaginationEllipsis, PaginationItem } from "@/styles/base-nova/ui/pagination"
// Feature UI is assembled from primitives.

// apps/v4/app/layout.tsx:98-113
<ThemeProvider>
  <LayoutProvider>
    <ActiveThemeProvider>
      <NuqsAdapter>{children}</NuqsAdapter>
    </ActiveThemeProvider>
  </LayoutProvider>
</ThemeProvider>
// Cross-cutting concerns compose as providers.
```

**The Aha Moment:** Composition makes the feature read like a parts list with clear ownership.

**Socratic Checkpoint:**  
1. Which primitives build a directory row?  
2. Which primitives build pagination?  
3. Which providers wrap the whole app?  
4. Why is provider order meaningful?  
5. Where would inheritance be awkward here?

How to self-grade: strong answers cite imports and provider composition, then explain responsibility boundaries.

**Connects To:** Mission 18, because composition is an architectural decision.

### Mission 17: TypeScript's Hidden Work
**Tier:** Mid-Level  
**Time Estimate:** 50 minutes  
**Goal:** See how arrays and schemas generate precise unions.

**The Concept:** TypeScript is doing inventory control. Instead of letting any style or theme string through, the code derives allowed values from the actual registry catalog.

**Design Intent Before You Read the Code:** Domain options should come from one source of truth. Poor design would accept a theme name in the URL that the registry cannot build.

**Find It In The Code:** Open `apps/v4/registry/config.ts:25-43`, `apps/v4/registry/config.ts:92-171`, and `apps/v4/app/(app)/create/lib/search-params.ts:43-97`.

```ts
// apps/v4/registry/config.ts:25-31
export type BaseName = Base["name"]
export type StyleName = Style["name"]
export type ThemeName = Theme["name"]
export type RegistryBasePart = (typeof REGISTRY_BASE_PARTS)[number]
// Types derive from real data arrays, not separate hand-written strings.

// apps/v4/registry/config.ts:92-107
base: z.enum(BASES.map((b) => b.name) as [BaseName, ...BaseName[]]),
style: z.enum(STYLES.map((s) => s.name) as [StyleName, ...StyleName[]]),
theme: z.enum(THEMES.map((t) => t.name) as [ThemeName, ...ThemeName[]]),
// Runtime validation uses the same domain lists.

// apps/v4/app/(app)/create/lib/search-params.ts:43-97
base: parseAsStringLiteral<BaseName>(BASES.map((b) => b.name)).withDefault(DEFAULT_CONFIG.base)
// URL parsing inherits the same finite options.
```

**The Aha Moment:** The best type definitions remove duplicate truth.

**Socratic Checkpoint:**  
1. Which types come from registry arrays?  
2. Which schema validates design-system config?  
3. Which parser validates URL strings?  
4. What bug appears if schema and URL parser drift?  
5. Where would you add a new radius option?

How to self-grade: strong answers connect `apps/v4/registry/config.ts:80-90`, `apps/v4/registry/config.ts:126-128`, and `apps/v4/app/(app)/create/lib/search-params.ts:77-79`.

**Connects To:** Mission 18 and Mission 22, because architecture and security rely on trustworthy contracts.

