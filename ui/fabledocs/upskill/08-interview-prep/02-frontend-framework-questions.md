# Frontend Framework Question Cards

Twelve cards on React / RSC / Next.js as this repo uses them. ≥60% anchored. Practice each aloud in ≤90 seconds.

---

## Q1: What's the difference between a Server and Client Component, and how do you decide?

Round: frontend
Testing: RSC mental model.
Repo anchor: [`component-preview.tsx`](../../../apps/v4/components/component-preview.tsx) (server, no `"use client"`) wrapping [`component-preview-tabs.tsx:1`](../../../apps/v4/components/component-preview-tabs.tsx#L1) (`"use client"`).
Junior: "server renders on the server, client in the browser."
Mid: server components run at build/request time, can touch the filesystem ([lib/registry.ts:157-168](../../../apps/v4/lib/registry.ts#L157-L168)), and ship *serialized output* not code; you make a component client-side only when it needs state/effects/events — here, one `useState` for a code toggle ([tabs:48](../../../apps/v4/components/component-preview-tabs.tsx#L48)).
Senior: the boundary is *capability-driven*, not file-driven; pushing it too high bloats the bundle; the composition trick is passing server-rendered `ReactNode` (highlighted source) as props to the client child so shiki never ships.
Follow-ups: "what can't cross the boundary?" (non-serializable props, except rendered children).

## Q2: How does this site pass server-rendered content into a client component?

Round: frontend
Testing: composition over the RSC boundary.
Repo anchor: [component-preview.tsx:83-110](../../../apps/v4/components/component-preview.tsx#L83-L110) passes `source`/`sourcePreview` (server-highlighted) as props to `ComponentPreviewTabs`.
Junior: "props."
Mid: children/ReactNode props are the sanctioned escape hatch — the server renders them, the client component just places them; the highlighting library stays server-side.
Senior: contrasts with the naive client-fetch version (waterfall + library in bundle + loading states for build-time-known data — see [04/03 Contrast 7](../04-code-reading-gym/03-fake-code-contrasts.md)); names the win as bundle size + TTI.
Follow-up: "why not a context provider?" (no reactivity needed; props suffice).

## Q3: SSG vs SSR vs ISR — which does this docs site use and why?

Round: frontend
Testing: rendering strategy tradeoffs.
Repo anchor: [docs page.tsx:16-22](../../../apps/v4/app/(app)/docs/%5B%5B...slug%5D%5D/page.tsx#L16-L22) — `dynamic = "force-static"`, `dynamicParams = false`, `generateStaticParams`.
Junior: names them.
Mid: this site is fully static — content is known at build time, so prerender everything; `dynamicParams = false` means an unknown slug 404s instead of rendering on demand.
Senior: the tradeoff — new docs require a rebuild (publish latency), bought in exchange for CDN-cacheable, zero-runtime-cost pages; when you'd switch to ISR (content changes between deploys without code changes).
Follow-up: "what breaks if you add a user-specific dashboard?" (can't be static — new tradeoff).

## Q4: What's a stale closure and where would one bite in React?

Round: frontend
Testing: hooks fundamentals.
Repo anchor: conceptual, but ground it — [component-preview-tabs.tsx:48,164-166](../../../apps/v4/components/component-preview-tabs.tsx#L164-L166) `setIsMobileCodeVisible(true)` is safe because it doesn't read prior state; contrast with a `setState(x => ...)` situation.
Junior: recites the definition.
Mid: an effect/callback capturing a render's variables that later runs with stale values; fix with functional updates or correct deps; this repo's tiny state surface *avoids* the problem by design (state pushed to leaves).
Senior: connects to dependency arrays as a footgun and why minimal client state is a *defense* against the whole class.
Follow-up: "how do you catch these?" (exhaustive-deps lint, which the repo runs — [eslint config](../../../apps/v4/eslint.config.mjs)).

## Q5: How should you decide where state lives?

Round: frontend
Testing: state placement judgment.
Repo anchor: the whole preview system holds exactly one `useState` ([tabs:48](../../../apps/v4/components/component-preview-tabs.tsx#L48)); RTL uses context only where cross-cutting ([tabs:60-108](../../../apps/v4/components/component-preview-tabs.tsx#L60-L108)).
Junior: "in the parent."
Mid: as low as possible; lift only when siblings share; context for genuinely cross-cutting concerns — this repo is a clinic in *not* over-centralizing.
Senior: names the cost of lifting (re-render scope, coupling) and the graceful-degradation touch — `useTranslation` tolerates a missing provider ([tabs:221-222](../../../apps/v4/components/component-preview-tabs.tsx#L221-L222)).
Follow-up: "when reach for jotai/redux?" (the repo has jotai for isolated demos, not core docs — scope the answer).

## Q6: Explain how shadcn's Button supports `asChild`.

Round: frontend (the signature shadcn question)
Testing: composition, polymorphism.
Repo anchor: [button.tsx:41-62](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L41-L62).
Junior: "it renders a different tag."
Mid: `asChild` swaps the element for Radix `Slot`, which *merges* the button's props/className onto its single child instead of rendering a wrapper — so `<Button asChild><a/></Button>` yields a styled anchor with button behavior.
Senior: contrasts with an `as` prop (type-unsafe, prop-collision-prone); notes the constraint (exactly one child or Slot throws) and the `data-slot`/`data-variant` attributes as a styling/testing contract.
Follow-up: "what if the child has its own onClick?" (Slot merges; discuss precedence).

## Q7: What does `cva` buy you over conditional classNames?

Round: frontend
Testing: styling architecture.
Repo anchor: [button.tsx:7-39](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L7-L39) + `VariantProps` type derivation ([47-49](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L47-L49)).
Junior: "it's cleaner."
Mid: variants become a typed, closed vocabulary (`VariantProps<typeof buttonVariants>`) with default variants; conflicting classes resolved by `cn`/tailwind-merge, not CSS specificity.
Senior: the design decision *is* the type — invalid variant combos won't compile; the cost is a runtime class-computation and merge step.
Follow-up: "how does tailwind-merge decide conflicts?" (last-wins by property group, not specificity).

## Q8: How does the site render arbitrary components by name without dynamic imports of variables?

Round: frontend
Testing: codegen/registry indexing.
Repo anchor: generated [`__index__.tsx`](../../../apps/v4/registry/__index__.tsx) + lookup [lib/registry.ts:94-101](../../../apps/v4/lib/registry.ts#L94-L101).
Junior: "import() the component."
Mid: bundlers can't handle `import(variable)`; a build step generates a static map `{name → lazy component}` so runtime is a typed object lookup (Pattern 13).
Senior: notes the generated-file boundary (never hand-edit) and the demo-index-first precedence with base fallback ([lib/registry.ts:30-45](../../../apps/v4/lib/registry.ts#L30-L45)).
Follow-up: "tradeoff?" (build coupling; stale index if build not run).

## Q9: How would you find and fix a bundle-size regression here?

Round: frontend / perf
Testing: measurement method.
Repo anchor: seven icon libraries in [apps/v4/package.json:32-37](../../../apps/v4/package.json#L32-L37) — a real suspect.
Junior: "remove big libraries."
Mid: `next build` route sizes first; check tree-shaking on the icon packages; confirm heavy libs (shiki, recharts) aren't in client bundles (they shouldn't be — server-rendered).
Senior: measure → localize to a route → confirm import is client-side → fix (dynamic import, server-render, or swap). Refuses to guess.
Follow-up: "how do icons leak into the client?" (importing a whole set in a client component).

## Q10: What accessibility affordances does the Button encode?

Round: frontend
Testing: a11y awareness (mid-level differentiator).
Repo anchor: [button.tsx:8](../../../apps/v4/registry/new-york-v4/ui/button.tsx#L8) — `focus-visible` rings, `disabled:pointer-events-none`, `aria-invalid` styling; `sr-only` labels used at call sites ([tabs:73](../../../apps/v4/components/component-preview-tabs.tsx#L73)).
Junior: "it's a button, it's accessible."
Mid: focus-visible (keyboard-only focus rings), disabled semantics, aria-invalid visual feedback, and screen-reader-only text for icon buttons.
Senior: notes `asChild` shifts a11y responsibility to the child element — a link-as-button must still be keyboard-operable; Radix primitives carry ARIA, but composed usage needs review.
Follow-up: "test a11y how?" (axe, keyboard traversal; not automated here — a gap).

## Q11: Why is there almost no client-side data fetching in the docs flow?

Round: frontend
Testing: data-fetching maturity.
Repo anchor: data comes from the filesystem at build time, LRU-cached ([lib/registry.ts:16-19](../../../apps/v4/lib/registry.ts#L16-L19)); no React Query/SWR in the docs path.
Junior: "they could use useEffect."
Mid: if data is known at build time, fetching it at build beats fetching at runtime — no waterfalls, no spinners, no client library.
Senior: the mature default is "push data to the earliest possible stage"; client fetching earns its place only for user-specific/real-time data; cites the LRU as the dev-mode concession.
Follow-up: "when would you add SWR?" (interactive, per-user, frequently-changing data).

## Q12: How does the RTL/i18n demo handle a missing context provider?

Round: frontend
Testing: robustness of custom hooks.
Repo anchor: [tabs:208-244, 221-222](../../../apps/v4/components/component-preview-tabs.tsx#L208-L244) — `useTranslation` falls back to local state when no `LanguageProvider` is present.
Junior: "wrap everything in the provider."
Mid: the hook is written to work with *or* without the provider (LTR path doesn't mount it), degrading to local state — so consumers can't crash by forgetting the provider.
Senior: names this as defensive hook design; the LTR/RTL asymmetry ([60-120](../../../apps/v4/components/component-preview-tabs.tsx#L60-L120)) is why the tolerance is necessary, not gold-plating.
Follow-up: "downside?" (silent wrong-locale if you *meant* to provide context — trades a crash for a quiet default).

---

Drill: pick Q1, Q6, and Q11 and record 90-second answers. Play them back — did each include an example, a tradeoff, and a failure mode? If any was a definition, redo it.
