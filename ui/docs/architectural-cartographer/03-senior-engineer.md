# Senior Engineer Guide

## Architectural Critique

Scalability: 4/5. The docs site is mostly static and content-driven through Fumadocs in `apps/v4/source.config.ts:26-39`, the docs route is forced static in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-22`, and registry item building uses a request-local LRU cache in `apps/v4/lib/registry.ts:13-19`. The main scaling caveat is large generated registry output and expensive build/capture scripts referenced in `apps/v4/package.json:12-16`.

TypeScript discipline: 4/5. Runtime boundaries use Zod heavily in `packages/shadcn/src/registry/schema.ts:6-207`, `apps/v4/registry/config.ts:92-171`, and `packages/shadcn/src/commands/add.ts:33-44`. The caveat is selective `any` and passthrough behavior, such as the registry item with source schema using `z.any()` and `.passthrough()` in `packages/shadcn/src/registry/resolver.ts:111-120`.

Separation of concerns: 4/5. Search input is presentational in `apps/v4/components/directory-search.tsx:13-57`, search state lives in `apps/v4/hooks/use-search-registry.ts:31-71`, and list rendering lives in `apps/v4/components/directory-list.tsx:162-321`. The caveat is that `DirectoryList` contains list rendering, pagination helpers, skeletons, and provider composition in one file in `apps/v4/components/directory-list.tsx:39-351`.

Testability: 3/5. The CLI has broad tests under `packages/shadcn/src/registry/*.test.ts` and utilities, and the create init route has tests in `apps/v4/app/(create)/init/route.test.ts:26-61`. The Registry Directory hook and list do not have direct tests in inspected files, even though pagination clamping and query reset logic live in `apps/v4/hooks/use-search-registry.ts:47-64`.

Maintainability: 4/5. Root scripts, workspace scripts, and contributor docs align in `package.json:12-33`, `apps/v4/package.json:5-20`, and `CONTRIBUTING.md:67-123`. The main maintainability risk is generated registry volume; contributors must remember to update every style and run `pnpm registry:build` according to `CONTRIBUTING.md:125-143`.

Security posture: 3/5. External registry code is a supply-chain risk, and the docs warn users to review third-party code in `apps/v4/content/docs/(root)/directory.mdx:8-13`. The installer validates file targets in `packages/shadcn/src/utils/add-components.ts:447-462` and fetcher maps auth errors in `packages/shadcn/src/registry/fetcher.ts:95-115`. The app itself has no first-party auth gate on inspected public routes in `apps/v4/app/(create)/init/route.ts:14-66` and `apps/v4/app/(create)/init/v0/route.ts:9-44`.

Performance: 4/5. Static docs, cached registry reads, parallel file reads, and promise cache are strengths in `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-22`, `apps/v4/lib/registry.ts:13-19`, `apps/v4/lib/registry.ts:156-168`, and `packages/shadcn/src/registry/fetcher.ts:24-47`. The main frontend risk is rendering raw SVG strings with `dangerouslySetInnerHTML` for every directory row in `apps/v4/components/directory-list.tsx:220-227`.

## Performance Audit

Finding 1: `DirectoryList` recomputes pagination number arrays on every render through `getPageNumbers(page, totalPages)` in `apps/v4/components/directory-list.tsx:280-297`. This is small today because page links are bounded by the helper in `apps/v4/components/directory-list.tsx:63-96`, so fix only if profiling shows repeated render pressure.

Corrected snippet:

```tsx
// In DirectoryList near apps/v4/components/directory-list.tsx:174-205
const pageNumbers = React.useMemo(
  () => getPageNumbers(page, totalPages),
  [page, totalPages]
)
// Then map pageNumbers instead of calling getPageNumbers inside JSX.
```

Finding 2: `useSearchRegistry` normalizes every registry name and description on each query change in `apps/v4/hooks/use-search-registry.ts:11-29`. This is acceptable for a small directory, but if `registry/directory.json` grows substantially, precomputing normalized fields avoids repeated string work.

Corrected snippet:

```ts
// Based on apps/v4/hooks/use-search-registry.ts:8-29
const indexedRegistries = globalRegistries.map((registry) => ({
  ...registry,
  _normalizedName: normalizeQuery(registry.name),
  _normalizedDescription: normalizeQuery(registry.description),
}))

const searchDirectory = (query: string | null) => {
  if (!query) return indexedRegistries
  const normalizedQuery = normalizeQuery(query)
  return indexedRegistries.filter((registry) =>
    registry._normalizedName.includes(normalizedQuery) ||
    registry._normalizedDescription.includes(normalizedQuery)
  )
}
```

Finding 3: CLI fetch caching stores promises indefinitely until cache clear in `packages/shadcn/src/registry/fetcher.ts:24-47`, while registry config cache is cleared when `useCache` is false in `packages/shadcn/src/registry/api.ts:121-160`. If long-lived processes use the CLI APIs, add a max-age or explicit invalidation path around `registryCache`.

Corrected snippet:

```ts
// Based on packages/shadcn/src/registry/fetcher.ts:24-47
const registryCache = new Map<string, { expiresAt: number; value: Promise<any> }>()
const ttl = 1000 * 60 * 5

if (options.useCache) {
  const cached = registryCache.get(url)
  if (cached && cached.expiresAt > Date.now()) return cached.value
}

if (options.useCache) {
  registryCache.set(url, { expiresAt: Date.now() + ttl, value: fetchPromise })
}
```

## Security Audit

Finding 1: `DirectoryList` renders registry logos using `dangerouslySetInnerHTML` in `apps/v4/components/directory-list.tsx:223-227`. Because data comes from checked-in `registry/directory.json` via `apps/v4/hooks/use-search-registry.ts:3-6`, the immediate risk is repository review quality, not arbitrary user input. A safer long-term pattern would sanitize or constrain allowed SVG elements during registry directory validation.

Corrected snippet:

```tsx
// Based on apps/v4/components/directory-list.tsx:223-227
<ItemMedia
  variant="image"
  aria-hidden="true"
  dangerouslySetInnerHTML={{ __html: sanitizeTrustedRegistryLogo(registry.logo) }}
/>
// Add sanitizeTrustedRegistryLogo near directory validation/build tooling, not inside render.
```

Finding 2: External registry fetching trusts remote JSON enough to install files after schema validation in `packages/shadcn/src/registry/resolver.ts:68-109` and `packages/shadcn/src/utils/add-components.ts:89-155`. The code mitigates path traversal by calling `validateFilesTarget` before writes in `packages/shadcn/src/utils/add-components.ts:99-104` and implementing `validateFilesTarget` in `packages/shadcn/src/utils/add-components.ts:447-462`. Keep this check mandatory for every new installer path.

Corrected snippet:

```ts
// Based on packages/shadcn/src/utils/add-components.ts:99-104
try {
  validateFilesTarget(tree.files ?? [], config.resolvedPaths.cwd)
  validateRegistryItemTrustPolicy(tree)
  // Trust policy could reject disallowed executable targets or require --yes for scripts.
} catch (error) {
  registrySpinner?.fail()
  return handleError(error)
}
```

Finding 3: `/init` and `/init/v0` are public routes that return generated registry JSON from query params in `apps/v4/app/(create)/init/route.ts:14-66` and `apps/v4/app/(create)/init/v0/route.ts:9-44`. They validate inputs with `parseDesignSystemConfig` in `apps/v4/app/(create)/init/parse-config.ts:47-53`, which is good. If abuse appears, add rate limiting at the route or platform layer because there is no first-party auth/session layer on these handlers.

## TypeScript Discipline Review

The strongest TypeScript pattern is "parse at boundaries, infer inside." `designSystemConfigSchema` parses query-derived design configs in `apps/v4/registry/config.ts:92-171`, and `DesignSystemConfig` is inferred from that schema in `apps/v4/registry/config.ts:171-189`.

The weakest TypeScript pattern is broad escape hatches at registry merge points. `registryItemWithSourceSchema` uses `config: z.any().optional()` and `.passthrough()` in `packages/shadcn/src/registry/resolver.ts:111-120`, which is pragmatic for registry compatibility but weakens static guarantees.

The most important review rule is to preserve runtime validation at route and network boundaries. `registryItemSchema.safeParse` in `apps/v4/app/(create)/init/route.ts:37-47` and `registryItemSchema.parse` in `packages/shadcn/src/registry/resolver.ts:79-104` are not optional niceties; they are system guardrails.

## Custom Abstractions Inventory

`useSearchRegistry` abstracts Registry Directory filtering, URL query state, pagination, hydration loading, and setters in `apps/v4/hooks/use-search-registry.ts:31-71`.

`useLayout` and `LayoutProvider` abstract fixed/full layout state, localStorage persistence, cross-tab storage events, DOM class application, and hydration-safe context in `apps/v4/hooks/use-layout.tsx:35-163`.

`ActiveThemeProvider` and `useThemeConfig` abstract active theme state and body class mutation in `apps/v4/components/active-theme.tsx:20-56`.

`fetchRegistry` abstracts registry URL resolution, headers, proxy, cache, status mapping, and JSON parsing in `packages/shadcn/src/registry/fetcher.ts:30-132`.

`resolveRegistryTree` abstracts dependency resolution, topological ordering, CSS/Tailwind/env/docs merging, file deduplication, and final tree validation in `packages/shadcn/src/registry/resolver.ts:124-363`.

`addComponents` abstracts project/workspace install modes and mutation ordering in `packages/shadcn/src/utils/add-components.ts:34-160` and `packages/shadcn/src/utils/add-components.ts:162-429`.

## Testing Assessment

The `/init` route is covered with tests for full registry base, pointer CSS, sparse output, and invalid config in `apps/v4/app/(create)/init/route.test.ts:26-61`.

Registry API cache behavior is tested around `getRegistriesConfig`, `getRegistries`, and `getRegistriesIndex` in `packages/shadcn/src/registry/api.test.ts:1499-1808`.

The risky untested behavior selected here is Registry Directory page reset when search changes. The hook implements `setQuery` by calling `setQuery(value)` and `setPage(null)` in `apps/v4/hooks/use-search-registry.ts:61-64`, but no inspected test directly covers that behavior.

Complete runnable test to add as `apps/v4/hooks/use-search-registry.test.tsx`:

```tsx
import { describe, expect, it, vi } from "vitest"
import { renderHook, act } from "@testing-library/react"

import { useSearchRegistry } from "./use-search-registry"

const setQueryMock = vi.fn()
const setPageMock = vi.fn()

vi.mock("nuqs", async () => {
  const actual = await vi.importActual<typeof import("nuqs")>("nuqs")
  return {
    ...actual,
    useQueryState: vi.fn((key: string) => {
      if (key === "q") return ["", setQueryMock]
      if (key === "page") return [3, setPageMock]
      return [null, vi.fn()]
    }),
  }
})

vi.mock("@/hooks/use-mounted", () => ({
  useMounted: () => true,
}))

describe("useSearchRegistry", () => {
  it("resets pagination when the search query changes", () => {
    const { result } = renderHook(() => useSearchRegistry())

    act(() => {
      result.current.setQuery("theme")
    })

    expect(setQueryMock).toHaveBeenCalledWith("theme")
    expect(setPageMock).toHaveBeenCalledWith(null)
  })
})
```

## Bug Injection Exercise

1. Symptom: Searching for `@acme` shows zero registries even though an Acme row exists. Test scenario: load `/docs/directory?q=@acme` and expect the Acme row to appear. Investigate normalization in `apps/v4/hooks/use-search-registry.ts:8-23`.

2. Symptom: Clicking a Registry Directory page number reloads the whole page instead of updating URL state. Test scenario: click page `2` with no modifier keys and assert no full navigation. Investigate `handlePageChange` in `apps/v4/components/directory-list.tsx:179-205`.

3. Symptom: `/init?base=bad` returns 500 instead of 400. Test scenario: call the route with invalid base and expect status 400. Investigate parse error path in `apps/v4/app/(create)/init/route.ts:14-25` and `apps/v4/app/(create)/init/parse-config.ts:47-53`.

4. Symptom: `shadcn add @private/button` sends no Authorization header. Test scenario: configure registries with headers and inspect fetch request headers. Investigate header context setup in `packages/shadcn/src/registry/resolver.ts:37-64` and fetch header application in `packages/shadcn/src/registry/fetcher.ts:51-65`.

5. Symptom: A malicious registry item writes `../../outside.ts`. Test scenario: resolve a registry item with unsafe target and expect install abort. Investigate `validateFilesTarget` in `packages/shadcn/src/utils/add-components.ts:447-462`.

## Git History Learning Exercise

1. `feat(directory): add URL-backed registry directory search` implies `apps/v4/content/docs/(root)/directory.mdx:1-15`, `apps/v4/components/directory-list.tsx:162-321`, and `apps/v4/hooks/use-search-registry.ts:31-71` likely changed together.

2. `fix(cli): reject unsafe registry file targets before writing` implies the security check in `packages/shadcn/src/utils/add-components.ts:99-104` and `packages/shadcn/src/utils/add-components.ts:447-462` was added or hardened.

3. `perf(registry): cache resolved website registry items` implies the LRU cache in `apps/v4/lib/registry.ts:13-19` and cache use in `apps/v4/lib/registry.ts:125-188` were introduced to reduce repeated file reads.

4. `refactor(create): encode design system changes into preset codes` implies changes around `DESIGN_SYSTEM_KEYS`, preset decoding, and setter behavior in `apps/v4/app/(app)/create/lib/search-params.ts:99-133` and `apps/v4/app/(app)/create/lib/search-params.ts:208-312`.

5. `test(init): cover sparse registry base output` implies tests near `apps/v4/app/(create)/init/route.test.ts:46-61` were added to protect the `only` query path in `apps/v4/app/(create)/init/route.ts:23-37`.

## If I Owned This Codebase

1. Add focused tests for `useSearchRegistry`. Effort: S. Impact: Medium. Reason: query reset and page clamp are core UX logic in `apps/v4/hooks/use-search-registry.ts:47-64`.

2. Extract Directory pagination helpers to a tested pure module. Effort: S. Impact: Medium. Reason: `getPageNumbers` has non-trivial ellipsis behavior in `apps/v4/components/directory-list.tsx:63-96`.

3. Add validation/sanitization for `registry/directory.json` logos during registry validation. Effort: M. Impact: High. Reason: logos are rendered as raw SVG strings in `apps/v4/components/directory-list.tsx:223-227`.

4. Add TTL or invalidation to CLI fetch cache for programmatic long-lived use. Effort: M. Impact: Medium. Reason: promise cache currently lives in module memory in `packages/shadcn/src/registry/fetcher.ts:24-47`.

5. Document "no DB/no first-party auth" in the main contributor docs. Effort: S. Impact: Medium. Reason: current contributor docs name major folders in `CONTRIBUTING.md:17-41` but do not explicitly state persistence/auth architecture.

6. Split `DirectoryList` into `DirectoryRows`, `DirectoryPagination`, and `DirectoryListSkeleton`. Effort: M. Impact: Medium. Reason: the file currently combines helpers, rendering, state consumption, and skeletons in `apps/v4/components/directory-list.tsx:39-351`.

