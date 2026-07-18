# User Stories

## Story 1: Rename the Directory Search Placeholder
**Difficulty:** Easy  
**Estimated Time:** 0.5 hours  
**Skills You'll Practice:** controlled inputs, component props, visual QA  
**The Story:** As a registry browser, I want the search box placeholder to say what I can search so that I understand the directory faster.

**Acceptance Criteria:**
- [ ] The Registry Directory search input uses a more specific placeholder than `Search`.
- [ ] The input remains controlled by the existing `query` prop.
- [ ] The clear button still clears the query.

**Files You'll Likely Touch:**  
`apps/v4/components/directory-search.tsx` - owns the search input markup and placeholder in `apps/v4/components/directory-search.tsx:28-33`.

**High-Level Implementation Plan:**
1. Open `apps/v4/components/directory-search.tsx`.
2. Modify the `placeholder` prop on `InputGroupInput` in `SearchDirectory`.
3. Verify `value={query}` and `onChange={(e) => setQuery(e.target.value)}` remain unchanged.
4. Load `/docs/directory` and confirm the input copy is clearer.

**Tips:**
- Keep the prop contract in `apps/v4/components/directory-search.tsx:13-21` unchanged.
- The clear behavior is `onClick={() => setQuery(null)}` in `apps/v4/components/directory-search.tsx:45-52`.
- Do not move state into this component; `useSearchRegistry` owns state in `apps/v4/hooks/use-search-registry.ts:31-71`.

**What Could Go Wrong:**
- You accidentally change `value` or `onChange`, making the input uncontrolled.
- You choose text too long for the input on mobile.

**Stretch Goal:** Add a title or aria-label refinement only if it improves accessibility without adding visual clutter.

**Connects To:** Story 2, because both stories change existing Registry Directory UI without changing data flow.

## Story 2: Add an Empty Search Result Message
**Difficulty:** Easy  
**Estimated Time:** 1 hour  
**Skills You'll Practice:** conditional rendering, empty states, hook outputs  
**The Story:** As a registry browser, I want a clear empty state when no registries match my search so that I know the search worked.

**Acceptance Criteria:**
- [ ] Searching for a nonsense query shows an empty state instead of only blank space.
- [ ] The empty state includes the current query text.
- [ ] Existing non-empty results and pagination still render normally.

**Files You'll Likely Touch:**  
`apps/v4/components/directory-list.tsx` - renders search, rows, pagination, and skeletons in `apps/v4/components/directory-list.tsx:207-321`.

**High-Level Implementation Plan:**
1. In `DirectoryList`, locate the block that renders `<ItemGroup>` and maps `paginatedRegistries` in `apps/v4/components/directory-list.tsx:219-260`.
2. Add a conditional branch when `registries.length === 0`.
3. Reuse existing UI primitives already imported in the file where possible.
4. Ensure pagination stays hidden because `totalPages > 1` is already checked in `apps/v4/components/directory-list.tsx:262-315`.

**Tips:**
- `registries` is the full filtered result set from `useSearchRegistry` in `apps/v4/components/directory-list.tsx:164-173`.
- Use `query` from the hook so the empty message reflects the URL-backed search.
- Keep `DirectoryListSkeleton` for loading only; it lives in `apps/v4/components/directory-list.tsx:323-351`.

**What Could Go Wrong:**
- You check `paginatedRegistries.length` and miss edge cases where page is out of range.
- You render empty state during hydration loading instead of after `isLoading` is false.

**Stretch Goal:** Add a one-click clear action that calls the existing `setQuery(null)`.

**Connects To:** Story 3, because an empty state prepares you to add more row-level UI detail.

## Story 3: Show Registry Homepage Domain
**Difficulty:** Easy  
**Estimated Time:** 1.5 hours  
**Skills You'll Practice:** URL parsing, conditional rendering, small helper functions  
**The Story:** As a registry browser, I want to see each registry's homepage domain so that I can recognize the maintainer before opening a new tab.

**Acceptance Criteria:**
- [ ] Each registry row displays a readable domain derived from `registry.homepage`.
- [ ] Broken or unexpected homepage strings do not crash the page.
- [ ] The existing homepage link still includes UTM parameters.

**Files You'll Likely Touch:**  
`apps/v4/components/directory-list.tsx` - already has `getHomepageUrl` in `apps/v4/components/directory-list.tsx:39-45` and row rendering in `apps/v4/components/directory-list.tsx:219-260`.

**High-Level Implementation Plan:**
1. Add a helper near `getHomepageUrl` to safely derive a hostname from `registry.homepage`.
2. Render the domain near `ItemDescription` in the row.
3. Keep the existing `href={getHomepageUrl(registry.homepage)}` link unchanged.
4. Test with a known registry and a temporary invalid homepage during local development.

**Tips:**
- `getHomepageUrl` already constructs a `URL` and appends UTM params in `apps/v4/components/directory-list.tsx:39-45`.
- Wrap domain parsing in `try/catch` because `new URL()` can throw.
- Keep metadata inside `ItemContent`, not `ItemActions`, because actions are hidden on mobile in `apps/v4/components/directory-list.tsx:246-254`.

**What Could Go Wrong:**
- A bad URL throws during render and blanks the directory.
- The domain duplicates visual hierarchy and competes with `ItemTitle`.

**Stretch Goal:** Add the domain to the empty-row screenshot checklist you use for visual QA.

**Connects To:** Story 4, because you will next read and group existing registry data.

## Story 4: Add a Featured Registries Section
**Difficulty:** Medium  
**Estimated Time:** 3 hours  
**Skills You'll Practice:** data filtering, component extraction, responsive layout  
**The Story:** As a registry browser, I want featured registries to appear above the full list so that I can discover high-signal registries quickly.

**Acceptance Criteria:**
- [ ] Featured registries render above the search input when no query is active.
- [ ] Featured registries are hidden or de-emphasized when a search query is active.
- [ ] Featured cards link to the same UTM-tagged homepage URL as list rows.
- [ ] The full directory list remains unchanged below the section.

**Files You'll Likely Touch:**  
`apps/v4/hooks/use-search-registry.ts` - imports and filters `globalRegistries` in `apps/v4/hooks/use-search-registry.ts:3-29`.  
`apps/v4/components/directory-list.tsx` - renders search and rows in `apps/v4/components/directory-list.tsx:207-321`.  
`apps/v4/registry/directory.json` - source data for directory entries imported by the hook in `apps/v4/hooks/use-search-registry.ts:3-6`.

**High-Level Implementation Plan:**
1. Inspect `apps/v4/registry/directory.json` to confirm whether entries already include a `featured` property.
2. If the field exists, derive featured entries in `useSearchRegistry`; if it does not, add it to a small number of entries.
3. Return `featuredRegistries` from `useSearchRegistry`.
4. In `DirectoryList`, render a small featured section before `<SearchDirectory>` when `!query`.
5. Reuse `getHomepageUrl` from `apps/v4/components/directory-list.tsx:39-45`.

**Tips:**
- Do not fetch remote data; directory data is local JSON via `apps/v4/hooks/use-search-registry.ts:3-6`.
- Keep search results based on the existing `registries` array so pagination behavior in `apps/v4/hooks/use-search-registry.ts:47-56` stays stable.
- Watch mobile layout because list rows already switch action placement in `apps/v4/components/directory-list.tsx:246-254`.

**What Could Go Wrong:**
- Featured entries appear twice in a confusing way.
- A new JSON field has inconsistent shape across entries.
- The featured section still shows during search and pushes results down.

**Stretch Goal:** Add a "Featured" label sourced from data rather than hard-coded position alone.

**Connects To:** Story 5, because both require reading existing data and shaping UI without new API routes.

## Story 5: Add a Registry Count Summary To the Directory Page
**Difficulty:** Medium  
**Estimated Time:** 2.5 hours  
**Skills You'll Practice:** MDX integration, derived data, component composition  
**The Story:** As a registry browser, I want a small summary of total and filtered registries so that I understand directory size at a glance.

**Acceptance Criteria:**
- [ ] The directory page shows total registry count.
- [ ] When searching, it shows filtered count and current query.
- [ ] Counts match the values used by the search input and pagination.
- [ ] The summary works inside the existing MDX docs page.

**Files You'll Likely Touch:**  
`apps/v4/components/directory-list.tsx` - already receives `registries` and `query` from the hook in `apps/v4/components/directory-list.tsx:162-173`.  
`apps/v4/hooks/use-search-registry.ts` - can return total count from `globalRegistries` in `apps/v4/hooks/use-search-registry.ts:3-6`.  
`apps/v4/content/docs/(root)/directory.mdx` - contains the page copy and `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:1-15`.

**High-Level Implementation Plan:**
1. Add `totalRegistries` to the hook return value.
2. Render a compact summary near the search input in `DirectoryList`.
3. Keep MDX unchanged unless the surrounding page copy needs a small wording update.
4. Verify counts match search input count from `apps/v4/components/directory-search.tsx:35-38`.

**Tips:**
- `registries.length` is filtered count; `globalRegistries.length` is total count.
- The hook return object is in `apps/v4/hooks/use-search-registry.ts:58-70`.
- Keep summary outside `SearchDirectory` if it combines total and filtered state.

**What Could Go Wrong:**
- Total count changes to filtered count accidentally.
- Summary renders before hydration and disagrees with client URL state.
- Text wraps poorly in the docs content column.

**Stretch Goal:** Show "page X of Y" using the existing `page` and `totalPages` values.

**Connects To:** Story 6, because you will next add a new route-backed data surface.

## Story 6: Add a Directory Metadata API Route
**Difficulty:** Medium  
**Estimated Time:** 4 hours  
**Skills You'll Practice:** Next route handlers, JSON response contracts, tests  
**The Story:** As a tooling user, I want an API endpoint that returns directory metadata so that external tools can show directory stats without scraping the docs page.

**Acceptance Criteria:**
- [ ] A new route returns JSON with total registry count.
- [ ] The route optionally accepts `q` and returns filtered count using the same search semantics as the UI.
- [ ] Invalid query input cannot crash the route.
- [ ] A route test covers total and filtered count.

**Files You'll Likely Touch:**  
`apps/v4/app/api/search/route.ts` - simple existing API route pattern in `apps/v4/app/api/search/route.ts:1-5`.  
`apps/v4/hooks/use-search-registry.ts` - current search normalization/filter logic in `apps/v4/hooks/use-search-registry.ts:8-29`.  
`apps/v4/app/(create)/init/route.test.ts` - example route test style in `apps/v4/app/(create)/init/route.test.ts:26-61`.  
`apps/v4/registry/directory.json` - local data source imported by the hook in `apps/v4/hooks/use-search-registry.ts:3-6`.

**High-Level Implementation Plan:**
1. Extract pure directory search helpers from `use-search-registry.ts` into a shared lib file under `apps/v4/lib` or keep duplicated only if you document why.
2. Add a new `apps/v4/app/api/directory/metadata/route.ts`.
3. In the route, read `request.nextUrl.searchParams.get("q")`.
4. Return `{ total, filtered, query }` as JSON.
5. Add a Vitest route test modeled after `apps/v4/app/(create)/init/route.test.ts:26-61`.

**Tips:**
- Keep React hooks out of route code; route handlers cannot call `useSearchRegistry`.
- Reuse the normalization behavior from `apps/v4/hooks/use-search-registry.ts:8-23` so UI and API agree.
- This repo has route handlers under `apps/v4/app`, for example `apps/v4/app/(create)/init/route.ts:14-66`.

**What Could Go Wrong:**
- You import a client hook into a server route and create a Next.js boundary error.
- UI search and API search drift because the normalization rules differ.
- The test assumes a specific registry count and becomes brittle when directory data changes.

**Stretch Goal:** Add a `featured` count if Story 4 has been completed.

**Connects To:** Story 7, because shared state/search semantics become more important when UI reads route data.

## Story 7: Add a Client-Side Directory Stats Panel
**Difficulty:** Medium  
**Estimated Time:** 5 hours  
**Skills You'll Practice:** client data fetching, loading states, API contracts, URL state  
**The Story:** As a registry browser, I want a small stats panel that updates with my current search so that I can see how many registries match without relying only on the input suffix.

**Acceptance Criteria:**
- [ ] The stats panel fetches the new metadata route from Story 6.
- [ ] The request includes the current `query`.
- [ ] Loading and error states are visible and unobtrusive.
- [ ] The panel does not break existing local filtering or pagination.

**Files You'll Likely Touch:**  
`apps/v4/components/directory-list.tsx` - owns Directory page composition in `apps/v4/components/directory-list.tsx:207-321`.  
`apps/v4/hooks/use-search-registry.ts` - owns current URL query in `apps/v4/hooks/use-search-registry.ts:31-71`.  
`apps/v4/app/api/directory/metadata/route.ts` - new route from Story 6.  
`apps/v4/package.json` - confirms SWR is available as a dependency in `apps/v4/package.json:72-76`.

**High-Level Implementation Plan:**
1. Create a small client component such as `DirectoryStatsPanel`.
2. Read `query` from `DirectoryList` and pass it into the panel.
3. Fetch `/api/directory/metadata?q=...` with `fetch` or SWR.
4. Render loading/error/success states.
5. Keep the existing `SearchDirectory` count until you decide the stats panel fully replaces it.

**Tips:**
- `DirectoryList` is already a client component in `apps/v4/components/directory-list.tsx:1-1`.
- Use `URLSearchParams` to encode query safely.
- Avoid double ownership: local list filtering should still come from `useSearchRegistry`.

**What Could Go Wrong:**
- Stats lag behind local filtering and confuse users.
- Error state takes too much vertical space.
- Fetch runs before hydration and uses an empty query unexpectedly.

**Stretch Goal:** Debounce stats fetches to match `useSearchRegistry` query debounce in `apps/v4/hooks/use-search-registry.ts:33-36`.

**Connects To:** Story 8, because you will next add route plus data validation for a richer full-stack feature.

## Story 8: Add Directory Categories
**Difficulty:** Hard  
**Estimated Time:** 8 hours  
**Skills You'll Practice:** static data modeling, filters, route contracts, UI state, tests  
**The Story:** As a registry browser, I want to filter registries by category so that I can find design systems, blocks, themes, or tools faster.

**Acceptance Criteria:**
- [ ] Directory entries can declare one or more categories in the static data source.
- [ ] The UI shows category filters.
- [ ] Category filters combine correctly with text search.
- [ ] The metadata API from Story 6 can return available categories and category-filtered counts.
- [ ] Tests cover category filtering in pure helper logic or route behavior.

**Files You'll Likely Touch:**  
`apps/v4/registry/directory.json` - static persistence source imported by directory search in `apps/v4/hooks/use-search-registry.ts:3-6`.  
`apps/v4/hooks/use-search-registry.ts` - text filtering and pagination in `apps/v4/hooks/use-search-registry.ts:25-56`.  
`apps/v4/components/directory-list.tsx` - UI composition and pagination in `apps/v4/components/directory-list.tsx:207-321`.  
`apps/v4/components/directory-search.tsx` - search input contract in `apps/v4/components/directory-search.tsx:13-57`.  
`apps/v4/app/api/directory/metadata/route.ts` - new API route from Story 6.  
`apps/v4/app/(create)/init/route.test.ts` - route test style in `apps/v4/app/(create)/init/route.test.ts:26-61`.

**High-Level Implementation Plan:**
1. Add `categories` arrays to selected entries in `apps/v4/registry/directory.json`.
2. Extract shared filtering logic if you have not already done so in Story 6.
3. Add URL state for selected category using the Nuqs pattern in `apps/v4/hooks/use-search-registry.ts:31-42`.
4. Update filtering so category and query both apply.
5. Add a category filter UI above the list.
6. Update metadata route to include categories and filtered counts.
7. Add tests for combined text/category filtering.

**Tips:**
- Treat `directory.json` as the persistence layer because this repo has no ORM-backed database in inspected app paths.
- Reset page when category changes, just like query reset in `apps/v4/hooks/use-search-registry.ts:61-64`.
- Keep category strings constrained by a small local constant to avoid typo categories.

**What Could Go Wrong:**
- Category changes do not reset pagination, leaving the user on an empty page.
- API and UI filtering drift because logic is duplicated.
- Existing directory entries without categories disappear unintentionally.

**Stretch Goal:** Add category chips to each registry row.

**Connects To:** Story 9, because categories prepare the directory for moderation or validation workflows.

## Story 9: Add Directory Validation For New Metadata
**Difficulty:** Hard  
**Estimated Time:** 8 hours  
**Skills You'll Practice:** schema validation, scripts, CI-friendly errors, data quality  
**The Story:** As a maintainer, I want directory metadata validated so that bad category or featured data cannot silently break the directory.

**Acceptance Criteria:**
- [ ] Directory entries are validated for required fields and new metadata fields.
- [ ] Invalid category values produce clear script errors.
- [ ] The validation script can run from an existing workspace script or a new script.
- [ ] Tests or sample invalid data cover at least one failure mode.

**Files You'll Likely Touch:**  
`apps/v4/scripts/validate-registries.mts` - existing validation script references `directory.json` validation in `apps/v4/scripts/validate-registries.mts:39-68`.  
`apps/v4/registry/directory.json` - data source to validate.  
`apps/v4/package.json` - has `validate:registries` script in `apps/v4/package.json:15-17`.  
`packages/shadcn/src/registry/schema.ts` - example of Zod schema style in `packages/shadcn/src/registry/schema.ts:6-207`.

**High-Level Implementation Plan:**
1. Open `apps/v4/scripts/validate-registries.mts` and find the existing directory validation block.
2. Add or extend a schema for directory entries.
3. Include category enum validation matching Story 8.
4. Ensure the script prints actionable errors with entry names.
5. Wire the script into `validate:registries` if it is not already covered.
6. Add a small test or documented manual validation case.

**Tips:**
- Follow the repo's Zod-heavy boundary style from `packages/shadcn/src/registry/schema.ts:6-207`.
- Avoid making every metadata field required unless every existing entry has it.
- Keep validation errors maintainer-friendly; they should name the registry entry.

**What Could Go Wrong:**
- Validation fails for all existing entries because optional fields are treated as required.
- The script validates generated public JSON instead of source `registry/directory.json`.
- Errors are technically correct but impossible to act on.

**Stretch Goal:** Validate `logo` strings against a safe subset before they are rendered with `dangerouslySetInnerHTML` in `apps/v4/components/directory-list.tsx:223-227`.

**Connects To:** Story 10, because validated metadata enables higher-stakes architecture changes.

## Story 10: Add Cached Directory Metadata With Trust-Aware Invalidation
**Difficulty:** Expert  
**Estimated Time:** 12-16 hours  
**Skills You'll Practice:** caching, architecture, route design, invalidation, security review  
**The Story:** As a maintainer, I want directory metadata computations cached safely so that category/stats APIs stay fast as the directory grows without hiding bad data changes.

**Acceptance Criteria:**
- [ ] Directory metadata route uses a cache for computed category/count summaries.
- [ ] Cache invalidation is deterministic in development and safe in production.
- [ ] Validation from Story 9 runs before cached metadata is considered valid.
- [ ] The implementation documents the difference between static file data and runtime cache.
- [ ] Tests cover cache hit, cache invalidation, and validation failure behavior.

**Files You'll Likely Touch:**  
`apps/v4/app/api/directory/metadata/route.ts` - route introduced in Story 6.  
`apps/v4/lib/registry.ts` - example website-side LRU cache in `apps/v4/lib/registry.ts:13-19`.  
`packages/shadcn/src/registry/fetcher.ts` - example CLI-side promise cache in `packages/shadcn/src/registry/fetcher.ts:24-47`.  
`apps/v4/scripts/validate-registries.mts` - validation path from Story 9.  
`apps/v4/registry/directory.json` - static source of truth.  
`apps/v4/package.json` - scripts for validation/build in `apps/v4/package.json:12-17`.

**High-Level Implementation Plan:**
1. Decide whether cache belongs in a new `apps/v4/lib/directory-metadata.ts` module rather than inside the route.
2. Model cache key from query/category filters plus a source-data version signal.
3. Use an LRU or simple memoization pattern inspired by `apps/v4/lib/registry.ts:13-19`.
4. Ensure development can pick up `directory.json` changes predictably.
5. Run validation before serving cached data or during build/validation script flow.
6. Add tests for cache hit and invalidation.
7. Document the cache behavior near the module.

**Tips:**
- Do not copy the CLI `Map` cache blindly; `packages/shadcn/src/registry/fetcher.ts:24-47` has different lifetime assumptions.
- Keep validation and caching separate so bad data cannot be hidden behind a stale success.
- Consider whether `validate:registries` from `apps/v4/package.json:15-17` should be the authoritative pre-build gate.
- Remember there is no database layer; `directory.json` remains the source of truth unless you design a new domain concept.

**What Could Go Wrong:**
- Cache serves stale category data after `directory.json` changes in development.
- Cache stores invalid metadata because validation happens after compute.
- Tests become order-dependent because cache state leaks between cases.

**Stretch Goal:** Add a diagnostic header or debug-only field showing cache status for local development.

**Connects To:** Future ownership work, because caching and validation decisions affect architecture, performance, and trust boundaries.

