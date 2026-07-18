# Trace Tables

Fill each table yourself first (columns: step, file:line, value shape, owner, transformation, risk), then compare. Values are illustrative but the *shapes* and control flow are verified against the code.

## Trace 1 (CLI→network→disk): `shadcn add @acme/navbar` with auth

Input state: `components.json` has `registries: {"@acme": {url: "https://r.acme.dev/{name}.json", headers: {"Authorization": "Bearer ${ACME_TOKEN}"}}}`; `ACME_TOKEN=tok_123` in `.env.local`.

| Step | File:line | Value | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [add.ts:65-69](../../../packages/shadcn/src/commands/add.ts#L65-L69) | `{components: ["@acme/navbar"], cwd: "/proj", ...}` | command | argv → validated options | bad flags die here |
| 2 | [add.ts:71](../../../packages/shadcn/src/commands/add.ts#L71) | `process.env.ACME_TOKEN = "tok_123"` | env-loader | .env file → process env | wrong cwd = no token |
| 3 | [parser.ts:12-18](../../../packages/shadcn/src/registry/parser.ts#L12-L18) | `{registry: "@acme", item: "navbar"}` | parser | string → tuple | grammar rejects `@-bad` |
| 4 | [builder.ts:52-76](../../../packages/shadcn/src/registry/builder.ts#L52-L76) | `"https://r.acme.dev/navbar.json"` | builder | `{name}` placeholder fill + env expand | `{style}` untouched (none here) |
| 5 | [builder.ts:78-96](../../../packages/shadcn/src/registry/builder.ts#L78-L96) | `{Authorization: "Bearer tok_123"}` | builder | `${ACME_TOKEN}` → value | unset var ⇒ header dropped silently |
| 6 | [context.ts:9-14](../../../packages/shadcn/src/registry/context.ts#L9-L14) | `{[url]: headers}` | context | stash by exact URL | shared module state |
| 7 | [fetcher.ts:52-65](../../../packages/shadcn/src/registry/fetcher.ts#L52-L65) | HTTP GET + headers | fetcher | request | no timeout |
| 8 | [resolver.ts:91-95](../../../packages/shadcn/src/registry/resolver.ts#L91-L95) | `RegistryItem` (parsed) | resolver | JSON → schema-validated item | `RegistryParseError` names the item |
| 9 | [add-components.ts:100-104](../../../packages/shadcn/src/utils/add-components.ts#L100-L104) | targets checked | security | tree → verdict | traversal aborts here |
| 10 | [update-files.ts:107-120](../../../packages/shadcn/src/utils/updaters/update-files.ts#L107-L120) | `/proj/components/navbar.tsx` | updater | item file → resolved path → transformed source → disk | overwrite gate |

## Trace 2 (persistence): one registry file becomes a project file

Follow a single file object `{path: "registry/new-york-v4/ui/button.tsx", type: "registry:ui", content: "..."}` through `updateFiles`. Key hops to find yourself, then verify: target resolution (type→default dir mapping vs explicit target — [lib/registry.ts:205-232](../../../apps/v4/lib/registry.ts#L205-L232) shows the *site's* version of the same defaulting; the CLI's is `resolveFilePath` in [update-files.ts](../../../packages/shadcn/src/utils/updaters/update-files.ts)), `isSrcDir` adjustment, existing-file comparison ([compare.ts](../../../packages/shadcn/src/utils/compare.ts)), transformer pipeline entry, final write + receipt.
Risk column highlights: framework detection wrong ⇒ file lands in `app/` vs `src/app/`; identical-content skip ⇒ receipt says "skipped," user thinks it failed.

## Trace 3 (auth/error): 401 from a private registry

| Step | File:line | Value | Risk/note |
| --- | --- | --- | --- |
| 1 | [fetcher.ts:62-65](../../../packages/shadcn/src/registry/fetcher.ts#L62-L65) | `response.status = 401` | — |
| 2 | [fetcher.ts:70-92](../../../packages/shadcn/src/registry/fetcher.ts#L70-L92) | body `{detail: "token expired"}` → `messageFromServer` | only if content-type JSON; RFC 7807 fields preferred |
| 3 | [fetcher.ts:95-97](../../../packages/shadcn/src/registry/fetcher.ts#L95-L97) | `RegistryUnauthorizedError(url, msg)` | typed, carries URL |
| 4 | [errors.ts](../../../packages/shadcn/src/registry/errors.ts) | class with user guidance | message quality = UX |
| 5 | [add.ts:310-315](../../../packages/shadcn/src/commands/add.ts#L310-L315) | `handleError(error)` in catch; context cleared in finally | `finally` runs even on exit path? (predict, then check what `handleError` does) |
| 6 | shell | exit code 1 | scripts/CI branch on it |

Extension: what happens to the *cache* on this failure? ([fetcher.ts:45-51](../../../packages/shadcn/src/registry/fetcher.ts#L45-L51) — the rejected promise is now cached for this URL.)

## Trace 4 (UI): docs page for `/docs/components/button`

| Step | File:line | Value shape | Note |
| --- | --- | --- | --- |
| 1 | build time | `generateStaticParams()` → `[{slug: ["components","button"]}, ...]` | [page.tsx:20-22](../../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx#L20-L22) |
| 2 | [page.tsx:75-82](../../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx#L75-L82) | `page.data` (fumadocs), `MDX = doc.body` | miss → `notFound()` |
| 3 | MDX render | `<ComponentPreview name="button-demo" />` | mapping via [mdx-components.tsx](../../../apps/v4/mdx-components.tsx) |
| 4 | [component-preview.tsx:69](../../../apps/v4/components/component-preview.tsx#L69) | `Component: React.ComponentType` | demo-index-first lookup ([lib/registry.ts:94-101](../../../apps/v4/lib/registry.ts#L94-L101)) |
| 5 | [component-preview.tsx:83-110](../../../apps/v4/components/component-preview.tsx#L83-L110) | `<ComponentPreviewTabs component source ...>` | server renders both; client gets nodes |
| 6 | [component-preview-tabs.tsx:48, 159-169](../../../apps/v4/components/component-preview-tabs.tsx#L159-L169) | `isMobileCodeVisible: boolean` | the only hydrated state in the trace |

Risk column to fill: where does a typo'd `name` surface, and where *doesn't* it (build passes!). Connect to Ticket 13.

## Trace 5 (background/build): one authored file → published JSON

`registry/bases/radix/ui/button.tsx` → styled variant per combination (transform via `shadcn/utils`, cache-keyed by content hash [build-registry.mts:77-99](../../../apps/v4/scripts/build-registry.mts#L77-L99)) → temp registry tree → `shadcn build` inlines content + validates ([build.ts:56-87](../../../packages/shadcn/src/commands/build.ts#L56-L87)) → `public/r/styles/{style}/button.json` → fetched in Trace 1.
Fill the risk column: stale cache (version constant), skipped-invalid item, formatting drift (prettier step).

---

Self-grade (all traces) — Basic: correct sequence of files. Solid: correct *value shapes* at each hop and one real risk per table. Strong: for each trace, you can name the single hop you'd put a breakpoint/log on to bisect the whole flow, and why it dominates (max information per observation).
