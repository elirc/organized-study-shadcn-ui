# Tier 3: Senior Missions

### Mission 18: Reverse-Engineer the Architecture Decisions
**Tier:** Senior  
**Time Estimate:** 60 minutes  
**Goal:** Infer why this system is split into website, registry, and CLI layers.

**The Concept:** Architecture is a set of tradeoffs made visible. Here, the showroom, warehouse, and delivery truck are separate so docs, registry source, and CLI installation can evolve independently.

**Design Intent Before You Read the Code:** The website should be static/content-heavy, the registry should be schema-driven, and the CLI should own project mutation. Poor architecture would make website route handlers write user project files.

**Find It In The Code:** Open `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-22`, `apps/v4/lib/registry.ts:103-188`, `packages/shadcn/src/registry/resolver.ts:124-363`, and `packages/shadcn/src/utils/add-components.ts:34-160`.

```ts
// apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-22
export const revalidate = false
export const dynamic = "force-static"
export const dynamicParams = false
// Docs are intended to be precomputed/static.

// packages/shadcn/src/utils/add-components.ts:116-155
await updateDependencies(...)
await updateTailwindConfig(...)
await updateFiles(...)
await updateCss(...)
// Project mutation belongs to the CLI installer, not the website docs page.
```

**The Aha Moment:** The codebase keeps display, registry modeling, and installation mutation in separate lanes.

**Socratic Checkpoint:**  
1. What evidence says docs are static?  
2. What evidence says registry items are schema modeled?  
3. What evidence says CLI owns mutation?  
4. Why is this split good for a component registry?  
5. What tradeoff does this split create?

How to self-grade: strong answers cite one website, one registry, and one installer line range.

**Connects To:** Mission 21 and Mission 22, because performance/security audits rely on architecture boundaries.

### Mission 19: Find the Bugs Before They Happen
**Tier:** Senior  
**Time Estimate:** 55 minutes  
**Goal:** Predict likely bugs from boundaries and state transitions.

**The Concept:** Bugs gather where data changes shape: URL string to config, registry JSON to files, search query to filtered list, remote response to typed item.

**Design Intent Before You Read the Code:** Boundary code should be suspicious by default. Poor review assumes a valid query, valid remote registry, or valid file target.

**Find It In The Code:** Open `apps/v4/app/(create)/init/parse-config.ts:47-53`, `packages/shadcn/src/registry/fetcher.ts:67-128`, `packages/shadcn/src/utils/add-components.ts:447-462`, and `apps/v4/hooks/use-search-registry.ts:47-64`.

```ts
// apps/v4/hooks/use-search-registry.ts:50-56
const currentPage = Math.max(1, Math.min(currentPageValue, totalPages))
const paginatedRegistries = registries.slice((currentPage - 1) * PAGE_SIZE, currentPage * PAGE_SIZE)
// If totalPages is 0, inspect whether currentPage and empty result UX still behave.

// packages/shadcn/src/utils/add-components.ts:456-459
if (!isSafeTarget(file.target, cwd)) {
  throw new Error(`We found an unsafe file path...`)
}
// Unsafe path protection is a must-test boundary.
```

**The Aha Moment:** Senior debugging starts before a bug report by identifying where invariants can fail.

**Socratic Checkpoint:**  
1. Which URL parsing bug would return 400?  
2. Which fetch bug would become a domain error?  
3. Which install bug would be security-sensitive?  
4. Which pagination edge case should be tested?  
5. Which bug would only appear after directory data grows?

How to self-grade: strong answers tie each predicted bug to a boundary line range and a user-visible symptom.

**Connects To:** Mission 20, because bug injection turns predictions into tests.

### Mission 20: The Bug Injection Challenge
**Tier:** Senior  
**Time Estimate:** 60 minutes  
**Goal:** Design tests from user-visible symptoms without modifying production code.

**The Concept:** A bug injection exercise is a fire drill for your mental model. You do not break the app; you describe how it would fail and how to catch it.

**Design Intent Before You Read the Code:** Tests should assert user-visible behavior or boundary guarantees. Poor tests only mirror implementation.

**Find It In The Code:** Open `apps/v4/app/(create)/init/route.test.ts:26-61`, `apps/v4/hooks/use-search-registry.ts:61-64`, and `packages/shadcn/src/utils/is-safe-target.test.ts`.

```ts
// apps/v4/app/(create)/init/route.test.ts:26-33
it("returns the full registry base when only is omitted", async () => {
  const response = await GET(makeRequest())
  expect(response.status).toBe(200)
})
// Tests call the route function directly and assert HTTP-level behavior.

// apps/v4/hooks/use-search-registry.ts:61-64
setQuery(value)
setPage(null)
// A bug would leave users on an out-of-range page after searching.
```

**The Aha Moment:** Good bug exercises name a symptom, not just a function.

**Socratic Checkpoint:**  
1. What test catches invalid `/init` config?  
2. What test catches search not resetting page?  
3. What test catches unsafe registry file targets?  
4. What test catches registry auth headers missing?  
5. What test catches empty result pagination weirdness?

How to self-grade: strong answers specify setup, action, and assertion for each symptom.

**Connects To:** Mission 23, because one exercise becomes a concrete test proposal.

### Mission 21: Performance X-Ray
**Tier:** Senior  
**Time Estimate:** 55 minutes  
**Goal:** Identify performance-sensitive paths and whether current choices are justified.

**The Concept:** Performance review is checking the conveyor belts. Static docs, local filtering, file reads, cache, and fetch fan-out each have a different bottleneck.

**Design Intent Before You Read the Code:** Static pages should avoid runtime work, repeated file reads should be cached, and network fetches should parallelize safely. Poor design would make every page view rebuild registry JSON.

**Find It In The Code:** Open `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-22`, `apps/v4/lib/registry.ts:13-19`, `apps/v4/lib/registry.ts:156-168`, `packages/shadcn/src/registry/fetcher.ts:39-128`, and `apps/v4/hooks/use-search-registry.ts:8-29`.

```ts
// apps/v4/lib/registry.ts:13-19
const registryCache = new LRUCache<string, any>({ max: 500, ttl: 1000 * 60 * 5 })
// Website registry reads are cached for repeated requests.

// packages/shadcn/src/registry/fetcher.ts:39-47
const results = await Promise.all(paths.map(async (path) => { ... }))
// CLI registry fetches fan out in parallel.

// apps/v4/hooks/use-search-registry.ts:8-29
const normalizeQuery = (query) => query.toLowerCase().replaceAll(" ", "").replaceAll("@", "")
// Local search recomputes normalization; acceptable until directory size grows.
```

**The Aha Moment:** The current performance posture is good for static/docs and moderate registry sizes, with known growth pressure around large local search and cache invalidation.

**Socratic Checkpoint:**  
1. What is statically generated?  
2. What is cached on the website side?  
3. What is cached on the CLI fetch side?  
4. What local operation grows with registry count?  
5. Where would you profile first?

How to self-grade: strong answers distinguish static rendering, LRU file cache, promise fetch cache, and local filtering cost.

**Connects To:** Mission 23, because tests can protect performance-sensitive behavior from regressions.

### Mission 22: The Security Audit
**Tier:** Senior  
**Time Estimate:** 70 minutes  
**Goal:** Audit trust boundaries around registry code.

**The Concept:** A component registry is a supply-chain product. The main security question is not "can users log in?" but "what code do we fetch, trust, display, and write?"

**Design Intent Before You Read the Code:** Third-party registry code should be treated as untrusted until validated; auth headers should be scoped; file targets should be safe; route inputs should be parsed. Poor design would let remote JSON write arbitrary files.

**Find It In The Code:** Open `apps/v4/content/docs/(root)/directory.mdx:8-13`, `packages/shadcn/src/registry/fetcher.ts:51-65`, `packages/shadcn/src/registry/fetcher.ts:95-115`, `packages/shadcn/src/utils/add-components.ts:447-462`, and `apps/v4/components/directory-list.tsx:223-227`.

```md
<!-- apps/v4/content/docs/(root)/directory.mdx:8-13 -->
Community registries are maintained by third-party developers. Always review code on installation.
<!-- Product docs correctly warn about supply-chain trust. -->
```

```ts
// packages/shadcn/src/registry/fetcher.ts:51-65
const headers = getRegistryHeadersFromContext(url)
for (const [key, value] of Object.entries(headers)) requestHeaders.set(key, value)
const response = await fetch(url, { agent, headers: requestHeaders })
// Auth headers are applied per resolved registry URL.
```

```tsx
// apps/v4/components/directory-list.tsx:223-227
dangerouslySetInnerHTML={{ __html: registry.logo }}
// Raw SVG logo rendering is a review hotspot even when source data is checked in.
```

**The Aha Moment:** This repo's security posture lives at registry trust boundaries more than user authentication.

**Socratic Checkpoint:**  
1. Where is third-party registry risk documented?  
2. Where are auth headers applied?  
3. Where are auth HTTP errors mapped?  
4. Where are unsafe file paths blocked?  
5. Which UI render path deserves sanitization review?

How to self-grade: strong answers cite all five boundary line ranges and explain the risk in product terms.

**Connects To:** Mission 24, because security-related commits often reveal architecture evolution.

### Mission 23: Write the Test That Doesn't Exist
**Tier:** Senior  
**Time Estimate:** 65 minutes  
**Goal:** Propose a focused test for a risky untested behavior.

**The Concept:** A good test is a future bug report written before the bug. Here, search-page reset is small, user-visible, and easy to regress.

**Design Intent Before You Read the Code:** Tests should protect behavior, not implementation trivia. Poor tests would assert every private helper call instead of the page-reset contract.

**Find It In The Code:** Open `apps/v4/hooks/use-search-registry.ts:31-71` and `apps/v4/app/(create)/init/route.test.ts:26-61`.

```ts
// apps/v4/hooks/use-search-registry.ts:61-64
setQuery: (value: string | null) => {
  setQuery(value)
  setPage(null)
}
// Behavior to test: any new query clears page so users do not stay on stale page 3.
```

```ts
// apps/v4/app/(create)/init/route.test.ts:31-33
expect(response.status).toBe(200)
expect(json).toEqual(buildRegistryBase(DEFAULT_CONFIG))
// Existing tests assert behavior through public outputs; follow this style.
```

**The Aha Moment:** The missing test should make the user's stale-page bug impossible to reintroduce quietly.

**Socratic Checkpoint:**  
1. What behavior is risky?  
2. What mocks are needed?  
3. What action triggers behavior?  
4. What assertion proves success?  
5. Why is this better than snapshotting the whole hook return?

How to self-grade: strong answers propose a Vitest hook test that mocks `nuqs` setters and asserts `setPage(null)` after `setQuery("x")`.

**Connects To:** Mission 24, because tests become part of project history.

### Mission 24: The Git History Tells a Story
**Tier:** Senior  
**Time Estimate:** 45 minutes  
**Goal:** Infer system evolution from realistic commit messages.

**The Concept:** Git history is archaeology. Even without running `git log`, you can infer which files would move together when a feature evolved.

**Design Intent Before You Read the Code:** Commit messages should reveal product areas and risk. Poor messages hide whether a change affected docs, registry contracts, CLI install behavior, or generated assets.

**Find It In The Code:** Open `CONTRIBUTING.md:144-173`, `apps/v4/content/docs/(root)/directory.mdx:1-15`, `apps/v4/hooks/use-search-registry.ts:31-71`, `packages/shadcn/src/registry/fetcher.ts:30-132`, and `packages/shadcn/src/utils/add-components.ts:447-462`.

```md
<!-- CONTRIBUTING.md:149-169 -->
category(scope or module): message
feat(components): add new prop to the avatar component
<!-- The repo documents conventional commit shape and examples. -->
```

Commit practice:

```text
feat(directory): add paginated registry search
// Expect docs MDX, use-search-registry, directory-list, and maybe directory JSON.

fix(cli): reject unsafe registry targets
// Expect add-components validation and is-safe-target tests.

perf(registry): cache local registry item reads
// Expect apps/v4/lib/registry.ts cache changes.
```

**The Aha Moment:** A good commit message narrows where reviewers should look first.

**Socratic Checkpoint:**  
1. What commit scope fits Registry Directory search?  
2. What files would change for unsafe target validation?  
3. What files would change for docs page rendering?  
4. What files would change for registry fetch auth?  
5. What message would you write for a test-only hook change?

How to self-grade: strong answers pair each commit message with likely file paths and line-range anchors.

**Connects To:** Mission 25 in `04-reference-artifacts.md`, because workflow references help you turn training into real project work.

