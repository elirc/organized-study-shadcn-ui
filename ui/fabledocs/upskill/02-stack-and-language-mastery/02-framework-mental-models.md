# Framework Mental Models

## React Server Components, as practiced here

Mental model: components are split into two programs. Server components run at build/request time on the server — they can read files, hit caches, and their output is *serialized UI*, not code. Client components (`"use client"`) ship to the browser and own state/effects/events. Props crossing the boundary must be serializable — **except** `ReactNode` children rendered by the server, which is the composition trick this repo leans on.

Where the repo uses it well:
- [`ComponentPreview`](../../../apps/v4/components/component-preview.tsx) (server: file reads via [lib/registry.ts:157-168](../../../apps/v4/lib/registry.ts#L157-L168), registry lookup) wraps [`ComponentPreviewTabs`](../../../apps/v4/components/component-preview-tabs.tsx#L1) (client: one `useState` at [L48](../../../apps/v4/components/component-preview-tabs.tsx#L48)). Syntax-highlighted source is rendered server-side and passed *down* as `source`/`sourcePreview` props ([component-preview.tsx:90-104](../../../apps/v4/components/component-preview.tsx#L90-L104)) — shiki never reaches the bundle.
- Whole docs tree is static: `dynamic = "force-static"`, `dynamicParams = false`, `generateStaticParams` ([docs page.tsx:16-22](../../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx#L16-L22)).
- Route groups organize layouts without URL segments: `(app)`, `(view)`, `(create)` under [apps/v4/app](../../../apps/v4/app).

Sharp edges:
- A server component importing anything with `"use client"` silently moves the boundary; audit with "what's in the client bundle and why."
- `server-only` package ([apps/v4/package.json:78](../../../apps/v4/package.json#L78)) exists precisely to make wrong imports fail at build — find where it's used (drill).
- The `"use server"` directive at [blocks.ts:1](../../../apps/v4/lib/blocks.ts#L1) marks server *actions* — for functions that are only helpers, that's a stronger contract than needed (**investigate**: are these invoked from client code as actions, or is the directive vestigial?).

Hooks discipline visible here: state is pushed to the lowest client leaf (one boolean for code visibility) instead of lifting everything to a page-level store. Context appears only where cross-cutting (`LanguageProvider` for RTL demos, [component-preview-tabs.tsx:60-108](../../../apps/v4/components/component-preview-tabs.tsx#L60-L108)) and the hook is written to tolerate a missing provider (comment at [221-222](../../../apps/v4/components/component-preview-tabs.tsx#L221-L222)) — a graceful-degradation pattern worth stealing.

## Component API design (the registry components themselves)

The house style, visible in [button.tsx](../../../apps/v4/registry/new-york-v4/ui/button.tsx):
- Native-first props: `React.ComponentProps<"button">` spread last so consumers can override anything ([L47, L59](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L47)).
- Variants as data: `cva` config ([L7-L39](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L7-L39)); types derived (`VariantProps`).
- Polymorphism via `asChild`/`Slot` ([L51](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L51)) instead of an `as` prop — merges props onto the child rather than guessing element types.
- Semantic hooks via `data-slot`/`data-variant`/`data-size` ([L55-L57](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L55-L57)) so CSS and tests can target *meaning*, not class soup.
- No `forwardRef` — React 19 ref-as-prop assumed ([apps/v4/package.json:68](../../../apps/v4/package.json#L68)).

## Next.js data story

There is no client data-fetching library (no React Query/SWR in the docs flow — SWR appears in package.json for isolated demos). Data = filesystem at build time, cached with an LRU ([lib/registry.ts:16-19](../../../apps/v4/lib/registry.ts#L16-L19)). When someone asks "how do you fetch data in Next," the mature answer starts with "prefer not to — push it to build time if the data allows," and this site is the proof it scales.

## Commander-as-framework

CLIs have frameworks too. Commander gives declarative routing ([index.ts:32-45](../../../packages/shadcn/src/index.ts#L32-L45)); each command file pairs a flags schema with an action ([add.ts:33-69](../../../packages/shadcn/src/commands/add.ts#L33-L69)). Same shape as a web route: declarative surface → validated input → handler. Transfer that mapping and CLI code stops looking exotic.

## Drills

1. Enumerate every `"use client"` file under `apps/v4/components` that `ComponentPreview` pulls in transitively (grep + follow imports). Self-grade — Strong: you can say what each one *needs* the client for in ≤5 words.
2. Take [component-preview.tsx](../../../apps/v4/components/component-preview.tsx) and sketch the wrong version: highlighting done in the client. List the three costs (bundle, TTI, source-in-payload).

## Interview angle

- "Server vs client components — where's the boundary?" → [08/02 Q1-Q4](../08-interview-prep/02-frontend-framework-questions.md).
- "How does shadcn's Button work?" → cva/Slot/data-attrs — [08/02 Q6](../08-interview-prep/02-frontend-framework-questions.md#q6).
- "State placement" → one-boolean story ([08/02 Q5](../08-interview-prep/02-frontend-framework-questions.md#q5)).
- "SSG vs SSR vs ISR" → force-static + generateStaticParams with real anchors.
