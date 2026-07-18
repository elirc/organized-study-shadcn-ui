# Domain Glossary

The nouns of this codebase, each with its defining code location. Confusables are grouped. Interviewers judge fluency partly by whether you use a codebase's own vocabulary precisely.

| Term | Meaning here | Defined / best seen at |
| --- | --- | --- |
| **Registry** | A collection of installable items served at a base URL; identified by `@namespace` | [`registrySchema`](../../../packages/shadcn/src/registry/schema.ts#L201-L205); `@shadcn` builtin at [constants.ts:43-45](../../../packages/shadcn/src/registry/constants.ts#L43-L45) |
| **Registry item** | One installable unit: files + deps + css + metadata, typed by 14-value enum | [`registryItemSchema`](../../../packages/shadcn/src/registry/schema.ts#L179-L191) |
| **`registryDependencies`** | Edges between items (vs npm `dependencies`) — drives graph resolution | [schema.ts:167](../../../packages/shadcn/src/registry/schema.ts#L167); consumed at [resolver.ts:157-186](../../../packages/shadcn/src/registry/resolver.ts#L157-L186) |
| **Style** | A complete visual variant of the whole component set (e.g. `new-york-v4`, `base-nova`); items exist *per style* | style path segment in [BUILTIN_REGISTRIES](../../../packages/shadcn/src/registry/constants.ts#L43-L45); `FALLBACK_STYLE` at [constants.ts:9](../../../packages/shadcn/src/registry/constants.ts#L9) |
| **Base** | The primitive library a style is built on: `radix` or `base` (Base UI); styles are named `{base}-{style}` | [apps/v4/registry/bases](../../../apps/v4/registry/bases); combinations at [build-registry.mts:60-67](../../../apps/v4/scripts/build-registry.mts#L60-L67) |
| **Base color** | A neutral palette (zinc, stone, mauve…) that seeds CSS variables | [constants.ts:11-40](../../../packages/shadcn/src/registry/constants.ts#L11-L40); fetched at [api.ts:199-207](../../../packages/shadcn/src/registry/api.ts#L199-L207) |
| **Theme** | A `registry:theme` item carrying `cssVars`; installs first by design | theme-first sort at [resolver.ts:294-302](../../../packages/shadcn/src/registry/resolver.ts#L294-L302) |
| **Preset** | A named bundle of init choices (base+style+baseColor+theme+font+icons…) | [`presetSchema`](../../../packages/shadcn/src/registry/schema.ts#L290-L311); fetched from `/r/config.json` ([api.ts:318-331](../../../packages/shadcn/src/registry/api.ts#L318-L331)) |
| **Block** | A composed multi-file section (login page, dashboard) — `registry:block` | listing logic in [lib/blocks.ts:21-72](../../../apps/v4/lib/blocks.ts#L21-L72); viewer iframe in [component-preview.tsx:32-67](../../../apps/v4/components/component-preview.tsx#L32-L67) |
| **Component vs UI item** | `registry:ui` = a primitive (button); `registry:component`/`registry:block` = compositions | type enum [schema.ts:81-98](../../../packages/shadcn/src/registry/schema.ts#L81-L98); routing consequences at [add-components.ts:261-265](../../../packages/shadcn/src/utils/add-components.ts#L261-L265) |
| **`components.json`** | Per-project config: style, aliases, tailwind paths, registries | [`rawConfigSchema`](../../../packages/shadcn/src/registry/schema.ts#L28-L62); discovery via cosmiconfig `explorer` ([get-config.ts](../../../packages/shadcn/src/utils/get-config.ts)) |
| **Alias** | Import prefix mapping (`@/components`, `~/lib`) reconciled between components.json and tsconfig paths | [schema.ts:53-59](../../../packages/shadcn/src/registry/schema.ts#L53-L59); resolution in [resolve-import.ts](../../../packages/shadcn/src/utils/resolve-import.ts) |
| **Target** | Where a registry file lands in the user project; *required* for `registry:file`/`registry:page` | [schema.ts:100-114](../../../packages/shadcn/src/registry/schema.ts#L100-L114); validated by [is-safe-target.ts](../../../packages/shadcn/src/utils/is-safe-target.ts) |
| **Namespace** | `@acme` prefix selecting a registry | grammar at [parser.ts:2](../../../packages/shadcn/src/registry/parser.ts#L2); discovery at [namespaces.ts:8-63](../../../packages/shadcn/src/registry/namespaces.ts#L8-L63) |
| **Universal item** | An item installable without a components.json/framework context | checked at [add.ts:108-111](../../../packages/shadcn/src/commands/add.ts#L108-L111) via [`isUniversalRegistryItem`](../../../packages/shadcn/src/registry/utils.ts) |
| **Updater** | A module applying one category of change to the user project (files, css, deps, env, fonts, tailwind) | [src/utils/updaters/](../../../packages/shadcn/src/utils/updaters) |
| **Transformer** | An AST pass adapting fetched source to the project | [transformers/index.ts:43-53](../../../packages/shadcn/src/utils/transformers/index.ts#L43-L53) |
| **Preflight** | Pre-command validation returning an error record | [src/preflights/](../../../packages/shadcn/src/preflights) |
| **Workspace config** | Multi-package monorepo mapping: which package receives ui/lib/hooks files | [`workspaceConfigSchema`](../../../packages/shadcn/src/registry/schema.ts#L79); used at [add-components.ts:54-65](../../../packages/shadcn/src/utils/add-components.ts#L54-L65) |
| **`__index__`** | Generated lookup maps (styles, bases, examples) — never hand-edit | [apps/v4/registry/__index__.tsx](../../../apps/v4/registry/__index__.tsx); consumed by [lib/registry.ts:9-11](../../../apps/v4/lib/registry.ts#L9-L11) |
| **v0 item** | Registry items served from v0.dev chat URLs (`/chat/b/`), special-cased | URL rewrite at [builder.ts:149-162](../../../packages/shadcn/src/registry/builder.ts#L149-L162); app-index update at [add.ts:256-258, 307-309](../../../packages/shadcn/src/commands/add.ts#L307-L309) |

## Confusables

- **`dependencies` vs `registryDependencies`** — npm packages vs other registry items. Mixing them up is the most common new-registry-author error.
- **Style vs theme vs base color** — style = whole component set variant; theme = CSS variable bundle; base color = the palette seeding a theme. A style *contains* components; a theme contains no files.
- **`registry` (the command)** vs **registry (the concept)** — there's a `shadcn registry` subcommand group ([commands/registry](../../../packages/shadcn/src/commands/registry)) for registry authors, distinct from the client code in `src/registry/`.
- **`add` vs `init`** — init establishes config + style index; add installs items (and will *run init for you* if config is missing — [add.ts:157-211](../../../packages/shadcn/src/commands/add.ts#L157-L211)).
- **`build` (CLI command) vs `registry:build` (site script)** — the CLI command compiles *one* registry.json for third-party authors ([build.ts](../../../packages/shadcn/src/commands/build.ts)); the site script orchestrates the full multi-style pipeline and *calls* the CLI ([apps/v4/package.json:17](../../../apps/v4/package.json#L17)).

Drill: without the table, define registry / item / style / base / block aloud in under a minute — then check yourself. These five come up in literally every conversation about this codebase.
