# User Story Build Path Journal

## Story Design Rationale

The story path starts with low-risk UI edits because `SearchDirectory` is a small controlled component with a clear prop contract in `apps/v4/components/directory-search.tsx:13-57`. It then moves into the fuller Registry Directory flow because MDX mounts `<DirectoryList />` in `apps/v4/content/docs/(root)/directory.mdx:1-15`, the hook owns query/page/filter state in `apps/v4/hooks/use-search-registry.ts:31-71`, and list rendering lives in `apps/v4/components/directory-list.tsx:162-321`.

Stories 1-3 touch one or two files so a newer engineer can practice reading a component without altering architecture. Stories 4-5 add existing-data UI because the directory imports local JSON from `apps/v4/hooks/use-search-registry.ts:3-6`. Stories 6-7 introduce a new API route, modeled after existing route handlers like `apps/v4/app/api/search/route.ts:1-5` and `apps/v4/app/(create)/init/route.ts:14-66`. Stories 8-10 add metadata, validation, and caching because those require product decisions around static persistence, trust, and growth.

## Important Constraint

This repository does not include a first-party ORM/database layer in the inspected app paths. Docs data comes from MDX through `apps/v4/source.config.ts:26-39`, directory data comes from `apps/v4/registry/directory.json` via `apps/v4/hooks/use-search-registry.ts:3-6`, and registry item data is read from files through `apps/v4/lib/registry.ts:125-188`. For the hard stories, `registry/directory.json` is therefore treated as the persistence layer unless the engineer intentionally designs a new storage concept.

## Senior Attention Points

A senior reviewer should watch for URL-state drift because `useSearchRegistry` stores query/page with Nuqs in `apps/v4/hooks/use-search-registry.ts:31-42` and resets page on query changes in `apps/v4/hooks/use-search-registry.ts:61-64`.

A senior reviewer should watch for API/UI search drift if filtering is duplicated between a new route and the hook; the current normalization and matching logic lives in `apps/v4/hooks/use-search-registry.ts:8-29`.

A senior reviewer should watch for unsafe raw logo rendering because directory rows use `dangerouslySetInnerHTML` for `registry.logo` in `apps/v4/components/directory-list.tsx:223-227`.

A senior reviewer should watch cache lifetime and invalidation because the website-side LRU pattern in `apps/v4/lib/registry.ts:13-19` and the CLI-side promise cache in `packages/shadcn/src/registry/fetcher.ts:24-47` solve different problems.

