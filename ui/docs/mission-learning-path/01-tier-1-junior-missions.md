# Tier 1: Junior Missions

### Mission 1: The App's Heartbeat
**Tier:** Junior  
**Time Estimate:** 25 minutes  
**Goal:** Identify how the website and CLI start.

**The Concept:** Entry points are the pulse of a system. In this app's domain, the website is the showroom and the CLI is the delivery truck; `apps/v4` shows components, while `packages/shadcn` installs them.

**Design Intent Before You Read the Code:** The root should orchestrate workspaces, `apps/v4` should run Next.js, and `packages/shadcn` should expose a CLI binary. Poor setup would make contributors guess which package owns which behavior.

**Find It In The Code:** Open `package.json:7-33`, `apps/v4/package.json:5-20`, `packages/shadcn/package.json:35-44`, and `packages/shadcn/src/index.ts:22-52`.

```json
// package.json:7-10
"workspaces": ["apps/*", "packages/*"]
// The root does not directly contain one app; it delegates to workspaces.

// apps/v4/package.json:5-14
"dev": "pnpm icons:dev & next dev --turbopack --port 4000"
// The website runs Next on port 4000 after icon generation starts.

// packages/shadcn/package.json:35-44
"bin": "./dist/index.js",
"dev": "tsup --watch"
// The CLI is built to dist and exposed as an executable.
```

```ts
// packages/shadcn/src/index.ts:22-52
const program = new Command().name("shadcn")
program.addCommand(init).addCommand(add).addCommand(registry)
program.parse()
// Commander receives argv, then dispatches to subcommands.
```

**The Aha Moment:** This repo is two products in one workspace: a website and an installer CLI.

**Socratic Checkpoint:**  
1. Which command runs the website?  
2. Which command watches the CLI source?  
3. Which file registers CLI commands?  
4. Why is the root `dev` script broader than `v4:dev`?  
5. What would break if `bin` pointed to the wrong file?

How to self-grade: strong answers cite `apps/v4/package.json:5-14`, `packages/shadcn/package.json:35-44`, and `packages/shadcn/src/index.ts:22-52`.

**Connects To:** Mission 2, because folder ownership only makes sense after you know the two entry points.

### Mission 2: The Folder Mental Map
**Tier:** Junior  
**Time Estimate:** 30 minutes  
**Goal:** Build a first-pass map of what each major folder owns.

**The Concept:** Folders are neighborhoods. In this repo, `content` is the written catalog, `components` are showroom fixtures, `registry` is the warehouse, and `packages/shadcn` is the delivery system.

**Design Intent Before You Read the Code:** Top-level folders should separate website, CLI, tests, templates, and generated support files. Poor separation would make a docs change look like a CLI change.

**Find It In The Code:** Open `CONTRIBUTING.md:17-41`, `apps/v4/source.config.ts:26-39`, and `packages/shadcn/src/index.ts:32-45`.

```md
<!-- CONTRIBUTING.md:35-41 -->
| `apps/v4/app`        | The Next.js application for the website. |
| `apps/v4/components` | The React components for the website.    |
| `apps/v4/content`    | The content for the website.             |
| `apps/v4/registry`   | The registry for the components.         |
| `packages/shadcn`    | The `shadcn` package.                    |
<!-- This table is the official folder ownership map. -->
```

```ts
// apps/v4/source.config.ts:26-39
export const docs = defineDocs({
  dir: "content/docs",
  // The docs system treats apps/v4/content/docs as source material.
})
```

**The Aha Moment:** Most confusion disappears once you stop treating generated registry artifacts as the main app.

**Socratic Checkpoint:**  
1. Where do website routes live?  
2. Where do reusable website components live?  
3. Where does docs content live?  
4. Where does registry source live?  
5. Where does CLI source live?

How to self-grade: strong answers cite `CONTRIBUTING.md:35-41` and explain one concrete file in each major area.

**Connects To:** Mission 3, because folder maps lead naturally into type contracts.

### Mission 3: TypeScript Is a Contract
**Tier:** Junior  
**Time Estimate:** 35 minutes  
**Goal:** Learn how this repo uses TypeScript and Zod to define valid shapes.

**The Concept:** A registry item is like a shipping label. If the label does not say what kind of package it is and where files go, the CLI cannot safely deliver it.

**Design Intent Before You Read the Code:** User input and registry JSON need runtime validation, while React props need compile-time clarity. Poor typing would let invalid registry files reach the installer.

**Find It In The Code:** Open `packages/shadcn/src/registry/schema.ts:81-114`, `packages/shadcn/src/registry/schema.ts:178-207`, and `apps/v4/components/directory-search.tsx:13-21`.

```ts
// packages/shadcn/src/registry/schema.ts:81-98
export const registryItemTypeSchema = z.enum([
  "registry:lib", "registry:block", "registry:component", "registry:ui",
  "registry:hook", "registry:page", "registry:file", "registry:theme",
  "registry:style", "registry:item", "registry:base", "registry:font",
])
// The allowed item types are a closed list.

// packages/shadcn/src/registry/schema.ts:193-199
export type RegistryItem = z.infer<typeof registryItemSchema>
// Zod schema becomes a TypeScript type after runtime validation is defined.
```

```tsx
// apps/v4/components/directory-search.tsx:13-21
export function SearchDirectory({ query, registriesCount, setQuery }: {
  query: string
  registriesCount: number
  setQuery: (value: string | null) => void
}) { /* ... */ }
// Props are a smaller contract: this component can render search without knowing the data source.
```

**The Aha Moment:** The repo uses Zod where data crosses trust boundaries and TypeScript props where components collaborate.

**Socratic Checkpoint:**  
1. Which schema defines registry item kinds?  
2. Which type is inferred from that schema?  
3. Why does `registry:file` need a target?  
4. What does `SearchDirectory` require from its parent?  
5. Which is runtime validation: props or Zod?

How to self-grade: strong answers distinguish compile-time props from runtime parsing using `packages/shadcn/src/registry/schema.ts:100-114`.

**Connects To:** Mission 4, because component props become easier to read once you see them as contracts.

### Mission 4: Your First React Component
**Tier:** Junior  
**Time Estimate:** 25 minutes  
**Goal:** Read a simple controlled input component.

**The Concept:** `SearchDirectory` is the search box on the registry shelf. It does not own the shelf; it only tells the shelf what the user typed.

**Design Intent Before You Read the Code:** The input should be controlled by parent state, show result count, and offer a clear button. Poor design would make search state hidden inside a component that pagination cannot reset.

**Find It In The Code:** Open `apps/v4/components/directory-search.tsx:13-57`.

```tsx
// apps/v4/components/directory-search.tsx:28-33
<InputGroupInput
  placeholder="Search"
  value={query}
  onChange={(e) => setQuery(e.target.value)}
/>
// Controlled input: displayed value comes from props, changes go through parent callback.

// apps/v4/components/directory-search.tsx:35-38
{registriesCount} {registriesCount === 1 ? "registry" : "registries"}
// The component receives the already-filtered count.

// apps/v4/components/directory-search.tsx:45-52
<InputGroupButton onClick={() => setQuery(null)}>
  <X />
</InputGroupButton>
// Clear action sends null, matching the hook's URL-state reset behavior.
```

**The Aha Moment:** Simple components should know only what they need to render and emit user intent.

**Socratic Checkpoint:**  
1. What makes this input controlled?  
2. What value clears search?  
3. Where does the count come from?  
4. Why is `setQuery` passed in?  
5. What would be harder if this component imported `directory.json` itself?

How to self-grade: strong answers cite `apps/v4/components/directory-search.tsx:13-21` and `apps/v4/components/directory-search.tsx:28-52`.

**Connects To:** Mission 6, because props as contracts are visible in this component.

### Mission 5: Your First Node.js Route
**Tier:** Junior  
**Time Estimate:** 30 minutes  
**Goal:** Understand a public Next.js route handler.

**The Concept:** `/init` is a design-system vending machine: query params go in, validated registry JSON comes out.

**Design Intent Before You Read the Code:** The route should validate input, return 400 for bad user config, validate output, and return JSON. Poor design would return malformed registry items to the CLI.

**Find It In The Code:** Open `apps/v4/app/(create)/init/route.ts:14-66` and `apps/v4/app/(create)/init/parse-config.ts:9-53`.

```ts
// apps/v4/app/(create)/init/route.ts:14-21
const searchParams = request.nextUrl.searchParams
const result = parseDesignSystemConfig(searchParams)
if (!result.success) {
  return NextResponse.json({ error: result.error }, { status: 400 })
}
// Query params are not trusted; invalid design choices get a 400.

// apps/v4/app/(create)/init/route.ts:34-47
const registryBase = onlyResult.parts
  ? buildPartialRegistryBase(result.data, onlyResult.parts)
  : buildRegistryBase(result.data)
const parseResult = registryItemSchema.safeParse(registryBase)
// Generated output must still match registry item schema.

// apps/v4/app/(create)/init/route.ts:56-64
return NextResponse.json(parseResult.data)
// Validated registry item becomes the route response.
```

**The Aha Moment:** Good routes validate both what comes in and what they generate.

**Socratic Checkpoint:**  
1. Where are query params read?  
2. What status code handles invalid user input?  
3. Which schema validates the response?  
4. What does `only` change?  
5. Where is analytics triggered?

How to self-grade: strong answers cite `apps/v4/app/(create)/init/route.ts:14-56`.

**Connects To:** Mission 12, because routes are API contracts.

### Mission 6: Props Are a Typed Contract
**Tier:** Junior  
**Time Estimate:** 25 minutes  
**Goal:** See how parent and child components divide responsibility.

**The Concept:** Props are a work order. `DirectoryList` says "render this query and count, and call me when it changes"; `SearchDirectory` does exactly that.

**Design Intent Before You Read the Code:** The parent should own state and data; the child should own markup and interactions. Poor design would duplicate filtering in multiple components.

**Find It In The Code:** Open `apps/v4/components/directory-list.tsx:162-218` and `apps/v4/components/directory-search.tsx:13-57`.

```tsx
// apps/v4/components/directory-list.tsx:164-173
const { query, registries, setQuery } = useSearchRegistry()
// Parent owns state and filtered data.

// apps/v4/components/directory-list.tsx:214-218
<SearchDirectory
  query={query}
  registriesCount={registries.length}
  setQuery={setQuery}
/>
// Parent passes only the child needs: value, count, callback.
```

**The Aha Moment:** A prop list is a design decision about who owns knowledge.

**Socratic Checkpoint:**  
1. Which component owns registry data?  
2. Which component owns input markup?  
3. Why does the child get `registries.length` instead of `registries`?  
4. What callback crosses the boundary?  
5. Where would you add a search placeholder change?

How to self-grade: strong answers cite both parent and child line ranges and keep responsibilities separate.

**Connects To:** Mission 9, because state ownership is the next level of prop reasoning.

### Mission 7: Following Data Into the App
**Tier:** Junior  
**Time Estimate:** 35 minutes  
**Goal:** Trace how Registry Directory data enters and renders.

**The Concept:** Registry directory data is like a catalog page in the warehouse. The app imports the catalog, filters it, slices a page, and displays rows.

**Design Intent Before You Read the Code:** Static directory data should be imported once, filtered predictably, and rendered from a single hook. Poor design would fetch on every keystroke for data that is already in the bundle.

**Find It In The Code:** Open `apps/v4/hooks/use-search-registry.ts:3-29`, `apps/v4/hooks/use-search-registry.ts:47-70`, and `apps/v4/components/directory-list.tsx:219-260`.

```ts
// apps/v4/hooks/use-search-registry.ts:3-6
import globalRegistries from "@/registry/directory.json"
const PAGE_SIZE = 10
// Data source is checked-in JSON; pagination size is local to the hook.

// apps/v4/hooks/use-search-registry.ts:25-29
const searchDirectory = (query: string | null) => {
  if (!query) return globalRegistries
  return globalRegistries.filter((registry) => finderFn(registry, query))
}
// Empty query returns all registries; non-empty query filters locally.

// apps/v4/hooks/use-search-registry.ts:53-56
const paginatedRegistries = registries.slice((currentPage - 1) * PAGE_SIZE, currentPage * PAGE_SIZE)
// The UI receives only the current page of results.
```

**The Aha Moment:** This feature has no backend/database request because its data is static JSON imported by a client hook.

**Socratic Checkpoint:**  
1. What is the source of registry directory data?  
2. What fields are searched?  
3. What is the page size?  
4. Where is slicing done?  
5. Where are rows rendered?

How to self-grade: strong answers cite `apps/v4/hooks/use-search-registry.ts:3-29` and `apps/v4/components/directory-list.tsx:219-260`.

**Connects To:** Mission 14, because this becomes one half of an end-to-end feature trace.

### Mission 8: Navigation Is the App's Skeleton
**Tier:** Junior  
**Time Estimate:** 30 minutes  
**Goal:** Trace how `/docs/directory` is reachable.

**The Concept:** Navigation is the showroom floor map. It tells users where components, blocks, charts, directory, and create flows live.

**Design Intent Before You Read the Code:** Navigation config should be centralized enough to keep labels and hrefs consistent. Poor design would hard-code route links in many unrelated components.

**Find It In The Code:** Open `apps/v4/lib/config.ts:1-37`, `apps/v4/app/(app)/docs/layout.tsx:1-25`, and `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:72-156`.

```ts
// apps/v4/lib/config.ts:11-36
navItems: [
  { href: "/docs/installation", label: "Docs" },
  { href: "/docs/directory", label: "Directory" },
  { href: "/create", label: "Create" },
]
// Top-level navigation is data, not scattered JSX.
```

```tsx
// apps/v4/app/(app)/docs/layout.tsx:20-21
<DocsSidebar tree={source.pageTree} />
<div className="h-full w-full">{children}</div>
// Docs layout pairs navigation tree with whatever docs page matched the URL.
```

**The Aha Moment:** Routing, content, and navigation cooperate: config points to URLs, Fumadocs supplies a tree, and the catch-all route renders pages.

**Socratic Checkpoint:**  
1. Where is the top nav item for Directory?  
2. What component renders docs sidebar navigation?  
3. What object supplies the page tree?  
4. Which route handles arbitrary docs slugs?  
5. What happens if a slug is missing?

How to self-grade: strong answers cite `apps/v4/lib/config.ts:11-36`, `apps/v4/app/(app)/docs/layout.tsx:20-21`, and `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:76-79`.

**Connects To:** Mission 9, because navigation becomes more useful once you understand URL-backed state.

