# Data Model and Persistence

No database. The data model is a **document schema** (registry items) and persistence is **two filesystems**: the published registry (immutable-ish build artifacts) and the user's project (mutable, precious). Learning to reason about this maps directly onto document stores and event-shaped systems — and onto the interview question "model this domain."

## Entities and relationships

```
Registry (name, homepage)                          registrySchema (schema.ts:201-205)
  └── items: RegistryItem[]                        registryItemSchema (schema.ts:179-191)
        ├── type: 14-value enum                    schema.ts:81-98
        ├── files[]: {path, content?, type, target?}   schema.ts:100-114 (target required for file/page)
        ├── dependencies[] (npm)  / devDependencies[]
        ├── registryDependencies[]  ──►  edges to other items (by name, @namespace, or URL)
        ├── cssVars {theme, light, dark}           schema.ts:126-130
        ├── css (recursive value tree)             schema.ts:132-141
        ├── envVars, fonts, tailwind, docs, categories, meta
        └── variants: registry:base carries config, registry:font carries font (schema.ts:179-191)

Config (components.json)                           rawConfigSchema (schema.ts:28-62, strict)
  ├── style, tailwind{css, baseColor, cssVariables, prefix}
  ├── aliases{components, utils, ui?, lib?, hooks?}
  └── registries: {"@ns": url | {url, params, headers}}   schema.ts:6-26
```

"Foreign keys" are **names resolved at install time** — `registryDependencies: ["button"]` resolves against style + registry context ([resolver.ts:98](../../../packages/shadcn/src/registry/resolver.ts#L98)), so referential integrity is *checked at read*, not write. Broken references surface as `RegistryNotFoundError` on the consumer's machine — the price of a decentralized system with no central write validator. (Third-party authors can pre-validate with `shadcn build`, which parses every item — [build.ts:72-80](../../../packages/shadcn/src/commands/build.ts#L72-L80).)

## Indexes

Literal index *files*, not B-trees: `/r/index.json` (all shadcn items, [api.ts:162-171](../../../packages/shadcn/src/registry/api.ts#L162-L171)), `/r/registries.json` (registry directory, [api.ts:284-304](../../../packages/shadcn/src/registry/api.ts#L284-L304)), `/r/styles/index.json`, `/r/colors/{base}.json`. Plus in-process indexes: the generated `__index__.tsx` maps and the LRU ([lib/registry.ts:16-19](../../../apps/v4/lib/registry.ts#L16-L19)). Same concept as DB indexing — precomputed lookup structures paid for at write (build) time — and saying so in an interview shows you see through implementations to concepts.

## Transactions and consistency

There are none, and the interesting engineering is how the repo copes:
- **Ordering as a substitute**: deps → files → CSS last ([add-components.ts:116-155](../../../packages/shadcn/src/utils/add-components.ts#L116-L155)) so observers (file watchers) see a usable state transition.
- **Idempotency as a substitute**: re-running `add` converges (env merge adds only new keys — [update-env-vars.ts:61-81](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L61-L81); file writes skip identical content via `isContentSame` — [update-files.ts import, L6](../../../packages/shadcn/src/utils/updaters/update-files.ts#L6)).
- **Backup/restore where stakes are highest**: init imports `createFileBackup`/`restoreFileBackup` ([init.ts:28-33](../../../packages/shadcn/src/commands/init.ts#L28-L33)) — manual compensation, the poor man's rollback.
- **Consistency between registry copies**: items are denormalized per style; the build pipeline is the single writer, which is what makes denormalization safe (see [08/04 Step 3](../08-interview-prep/04-system-design-from-this-repo.md)).

## "How to safely change the schema" (the migration playbook)

Suppose you add a required field `license` to registry items. The naive change breaks: every third-party registry (their items no longer parse), every old CLI (new registries emit a field strict parsers may reject — though items are passthrough, config is strict), and the hand-synced JSON Schema ([schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4)).

The playbook this repo's structure implies:
1. Add as `.optional()` — additive first, always ([registryItemCommonSchema, schema.ts:158-176](../../../packages/shadcn/src/registry/schema.ts#L158-L176) is visibly the residue of many such additions: `envVars`, `categories`, `docs` are all optional).
2. Update the JSON Schema copy in the same PR (the comment demands it).
3. Emit it from the build ([build.ts:59-61](../../../packages/shadcn/src/commands/build.ts#L59-L61) stamps `$schema` — versioned schema URLs are the escape hatch if a breaking change is ever unavoidable).
4. Consume defensively for one deprecation window; only then consider requiring it.
5. The `Accept: application/vnd.shadcn.v1+json` media type ([fetcher.ts:54](../../../packages/shadcn/src/registry/fetcher.ts#L54)) is the reserved big-red-button for a v2 format — mention it as the *last* resort, not the first.

**Rollback story**: schema changes ship inside the npm package; rollback = publish a patch reverting the schema. Registry *content* rollback = rebuild + redeploy static files. Neither touches user machines retroactively — installed code stays installed. State the blast radius: bad schema release affects new installs only, until fixed.

## Drills

1. Model the same domain as SQL tables (items, files, edges, registries). Where does your design store `cssVars`? Now defend the document model against your own tables — which query patterns favor each? (This is [08/03 Q4](../08-interview-prep/03-api-and-data-modeling-questions.md) rehearsal.)
2. Find three optional fields on `registryItemCommonSchema` and reconstruct (hypothesize) the order they were added in. What does optionality *cost* consumers? (Every reader handles absence forever.)
3. Write the PR checklist for adding `envVars` if it didn't exist — which files, which tests, which docs, which JSON Schema.

Interview angle: "How do you evolve a schema without breaking consumers?" — additive-optional → dual-write window → require later; plus content-negotiation reserve. You can narrate it against a real multi-party contract instead of a hypothetical.
