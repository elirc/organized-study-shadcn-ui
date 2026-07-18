# Annotation Drills

Ten real excerpts. For each: open the anchor, and annotate **inputs, outputs, dependencies, invariants, side effects, failure modes** before reading the "what to notice" notes. Use the rubric at the bottom for every drill — the same six-column table, every time. Time budget: 15-20 minutes each.

---

## Drill 1: `isSafeTarget`

Anchor: [`packages/shadcn/src/utils/is-safe-target.ts#L3-L98`](../../../packages/shadcn/src/utils/is-safe-target.ts#L3-L98)
Annotate first. Then check yourself:
- Inputs: `targetPath` (hostile — comes from registry JSON), `cwd` (trusted).
- Output: boolean — but the *meaning* is "may we write here?"
- Invariant: no write escapes `cwd`. Note the `[...]` carve-out ([31-35](../../../packages/shadcn/src/utils/is-safe-target.ts#L31-L35)) weakening it for framework route conventions.
- Side effects: none — pure function; that's what makes its 98 lines testable.
- Failure modes: false negatives block legit targets (annoying); false positives write outside cwd (catastrophic). Asymmetric cost → the code prefers rejecting.
- Senior noticing: the decode-until-stable loop ([12-22](../../../packages/shadcn/src/utils/is-safe-target.ts#L12-L22)); the Windows drive-letter branch ([79-84](../../../packages/shadcn/src/utils/is-safe-target.ts#L79-L84)) doing prefix-match without a separator — write the attack string.

## Drill 2: `fetchRegistry`

Anchor: [`packages/shadcn/src/registry/fetcher.ts#L30-L132`](../../../packages/shadcn/src/registry/fetcher.ts#L30-L132)
- Inputs: paths (may be full URLs or registry-relative), options.useCache.
- Dependencies: module-level `registryCache`, `getRegistryHeadersFromContext` (hidden input! headers arrive via shared state, not parameters — annotate this as a *dependency you can't see in the signature*).
- Invariant: same URL never fetched twice per process (when caching) — including *concurrently*.
- Failure modes: rejected promise cached; server not honoring RFC 7807 degrades messages; `https_proxy` env silently changes transport ([20-22](../../../packages/shadcn/src/registry/fetcher.ts#L20-L22)).
- Senior noticing: `catch (error) { throw error }` at [129-131](../../../packages/shadcn/src/registry/fetcher.ts#L129-L131) is a no-op wrapper — historical residue worth flagging in review.

## Drill 3: `resolveRegistryTree` merge section

Anchor: [`resolver.ts#L289-L364`](../../../packages/shadcn/src/registry/resolver.ts#L289-L364)
- Invariants: (1) payload is topologically sorted before merging; (2) themes precede everything; (3) output always re-validated by `registryResolvedItemsTreeSchema`.
- Hidden coupling: `deepmerge` order ← sort order ← `_source` hashing. Three functions apart, one invariant.
- Failure modes: two items targeting one path — dedupe at [332-335](../../../packages/shadcn/src/registry/resolver.ts#L332-L335) picks a winner silently.
- Senior noticing: `docs` concatenation ([319-324](../../../packages/shadcn/src/registry/resolver.ts#L319-L324)) has no dedupe — cross-check with Ticket 10.

## Drill 4: `addWorkspaceComponents` file routing

Anchor: [`add-components.ts#L258-L347`](../../../packages/shadcn/src/utils/add-components.ts#L258-L347)
- Inputs: resolved tree + a `workspaceConfig` mapping alias keys to per-package configs.
- What to annotate: the routing decision — target alias in `file.target` (`@ui/...`) wins over file-type mapping ([269-281](../../../packages/shadcn/src/utils/add-components.ts#L269-L281)); `registry:ui` → ui package, hooks → hooks package, default → app.
- Invariant: every file lands in exactly one package; global concerns (deps, tailwind, css) go to the **ui** package ([204-208](../../../packages/shadcn/src/utils/add-components.ts#L204-L208)), fonts to the **app** ([250-255](../../../packages/shadcn/src/utils/add-components.ts#L250-L255)) — annotate *why they differ* (fonts edit `app/layout.tsx`).
- Failure modes: a file typed `registry:lib` but targeted `@hooks/x` — which wins and is that right?

## Drill 5: `Button`

Anchor: [`apps/v4/registry/new-york-v4/ui/button.tsx#L41-L62`](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L41-L62)
- Inputs: props = native button props ∪ variant props ∪ `asChild`.
- Invariant: `data-slot`/`data-variant`/`data-size` always present — a queryable styling contract downstream CSS relies on.
- Failure modes: `asChild` with 0 or 2 children (Slot throws); `className` conflicts resolved by `cn` (tailwind-merge) — last-conflicting-class wins, *not* CSS specificity.
- Senior noticing: no `React.forwardRef` — React 19 passes `ref` as a prop; this file quietly assumes React 19 (check [apps/v4/package.json:68](../../../apps/v4/package.json#L68)). That's a *runtime floor* encoded in style.

## Drill 6: `getRegistryItem` (site)

Anchor: [`apps/v4/lib/registry.ts#L125-L188`](../../../apps/v4/lib/registry.ts#L125-L188)
- Side effects: LRU cache writes — including caching `null` for misses ([136-138, 151-154](../../../apps/v4/lib/registry.ts#L136-L154)). Negative caching: annotate the tradeoff (miss storms vs 5-minute wrong-404s during authoring).
- Invariant: whatever leaves this function passed `registryItemSchema` twice (before and after file reads).
- Failure modes: schema failure logs and returns null — the docs page then renders "not found" rather than crashing (find where: [component-preview.tsx:71-81](../../../apps/v4/components/component-preview.tsx#L71-L81)).

## Drill 7: `updateEnvVars`

Anchor: [`update-env-vars.ts#L15-L108`](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L15-L108)
- Invariant: existing user values are never modified — add-only merge.
- Output: a *report* (`envVarsAdded`, `envFileUpdated`, `envFileCreated`) — annotate that updaters return receipts, enabling the summary UX.
- Failure modes: two env files present (`.env` and `.env.local`) — which wins ([41-47](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L41-L47) defers to `findExistingEnvFile` precedence — go read its order in [env-helpers.ts](../../../packages/shadcn/src/utils/env-helpers.ts)).

## Drill 8: `searchRegistries`

Anchor: [`registry/search.ts#L8-L62`](../../../packages/shadcn/src/registry/search.ts#L8-L62)
- Data shape transformation: registry items → search items (name/type/description/registry/`addCommandArgument`) — annotate that the output embeds a *command*, coupling search results to CLI invocation syntax.
- Failure modes: serial `for...of` over registries ([22-37](../../../packages/shadcn/src/registry/search.ts#L22-L37)) — N registries = N sequential fetches; pagination applied *after* full concat (memory grows with total items).
- Senior noticing: `limit: allItems.length` passed to fuzzysort ([40-44](../../../packages/shadcn/src/registry/search.ts#L40-L44)) — filtering happens post-hoc; fine now, worth a comment.

## Drill 9: `ComponentPreviewTabs`

Anchor: [`apps/v4/components/component-preview-tabs.tsx#L25-L177`](../../../apps/v4/components/component-preview-tabs.tsx#L25-L177)
- Inputs: `component`, `source`, `sourcePreview` — all **ReactNode props rendered by the server parent**. Annotate the boundary: this client component never fetches or highlights anything.
- State: exactly one `useState` ([48](../../../apps/v4/components/component-preview-tabs.tsx#L48)).
- Failure modes: RTL branch wraps in `LanguageProvider` while LTR doesn't ([60-120](../../../apps/v4/components/component-preview-tabs.tsx#L60-L120)) — `useTranslation` must therefore handle missing context (annotate where that's documented: comment at [221-222](../../../apps/v4/components/component-preview-tabs.tsx#L221-L222)).

## Drill 10: `build` command

Anchor: [`commands/build.ts#L33-L100`](../../../packages/shadcn/src/commands/build.ts#L33-L100)
- Invariant: every emitted JSON validated by `registryItemSchema` — the *publisher-side* half of the shared contract.
- Failure modes: invalid item is logged and skipped ([72-80](../../../packages/shadcn/src/commands/build.ts#L72-L80)) — build "succeeds" while output is incomplete. Annotate who suffers and when they find out (a consumer, at install time).
- Senior noticing: shadowed variable `result` (outer parse at [44](../../../packages/shadcn/src/commands/build.ts#L44), inner per-item at [72](../../../packages/shadcn/src/commands/build.ts#L72)) — legal, mildly hazardous, review-comment-worthy.

---

## Self-grading rubric (apply to every drill)

| Level | Observable behavior |
| --- | --- |
| Basic | Correctly listed explicit inputs/outputs and named the file's purpose. |
| Solid | Found the *hidden* dependencies (module state, env, call-order) and at least one real failure mode with the line that causes it. |
| Strong | Stated the invariant in one sentence, identified who breaks if it's violated, proposed the test that would pin it, and flagged one thing you'd raise in review that isn't a bug. |

If you're consistently Basic: you're reading code as prose. Slow down and ask "what does this line *assume*?" per line. If you're Solid but not Strong: you see mechanics but not contracts — before each drill, write "the invariant is probably ___" and grade your prediction.
