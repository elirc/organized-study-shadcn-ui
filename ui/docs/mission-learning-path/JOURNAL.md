# Mission Learning Path Journal

## Mission Design Rationale

The mission order follows the way a working engineer earns context in this repo: root scripts and layouts first, feature folders next, TypeScript contracts before API boundaries, then state, side effects, registry resolution, review, debugging, testing, and ownership.

The Junior tier uses the website and Registry Directory because those paths are visible, concrete, and linearly traceable: MDX enters at `apps/v4/content/docs/(root)/directory.mdx:1-15`, MDX components are registered in `apps/v4/mdx-components.tsx:443-459`, state lives in `apps/v4/hooks/use-search-registry.ts:31-71`, and rows render in `apps/v4/components/directory-list.tsx:162-321`.

The Mid-Level tier uses the create routes and CLI registry engine because they require understanding contracts across URL params, Zod schemas, Next route handlers, fetchers, resolvers, and file updaters. The main anchors are `apps/v4/app/(create)/init/route.ts:14-66`, `apps/v4/registry/config.ts:92-171`, `packages/shadcn/src/registry/fetcher.ts:30-132`, `packages/shadcn/src/registry/resolver.ts:124-363`, and `packages/shadcn/src/utils/add-components.ts:34-160`.

The Senior tier forces skepticism. The codebase has explicit third-party registry trust warnings in `apps/v4/content/docs/(root)/directory.mdx:8-13`, target path validation in `packages/shadcn/src/utils/add-components.ts:447-462`, raw SVG rendering in `apps/v4/components/directory-list.tsx:223-227`, and cache behavior in `apps/v4/lib/registry.ts:13-19` and `packages/shadcn/src/registry/fetcher.ts:24-47`.

## Skills By Tier

Junior missions build code-reading muscle: finding entry points, mapping folders, reading props, following one component, and recognizing that this repo has no first-party database/auth layer in the inspected app routes and data paths.

Mid-Level missions build trace muscle: URL state, custom hooks, side effects, route contracts, registry fetch/resolve/install paths, and diff review.

Senior missions build ownership muscle: architectural tradeoffs, bug prediction, performance/security review, test selection, and git-history inference.

## What A Senior Does Differently

A senior engineer keeps evidence close. When they say "this is static," they cite `apps/v4/app/(app)/docs/[[...slug]]/page.tsx:16-22`. When they say "this can write files," they cite `packages/shadcn/src/utils/add-components.ts:135-155`. When they say "this is supply-chain-sensitive," they cite external registry fetching in `packages/shadcn/src/registry/fetcher.ts:30-132` and target validation in `packages/shadcn/src/utils/add-components.ts:447-462`.

