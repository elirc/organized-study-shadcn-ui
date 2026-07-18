# Tooling and Build System

"Build" means four different things in this repo. Being able to keep them straight — and explain *why each exists* — is exactly the tooling literacy mid-level interviews probe.

## Build #1: the CLI (tsup)

`pnpm shadcn:build` → tsup bundles `src/` to `dist/` ESM with type declarations ([packages/shadcn/package.json:65-66](../../../packages/shadcn/package.json#L65-L66), [tsup.config.ts](../../../packages/shadcn/tsup.config.ts)). Why a bundler for Node code at all? (a) path-alias resolution (`@/src/...` doesn't exist at runtime), (b) single-file-ish startup for `npx` latency, (c) the exports map points at `dist/*` so the built artifact *is* the package. Consequence you will hit: **tests run `dist`** ([helpers.ts:11](../../../packages/tests/src/utils/helpers.ts#L11)) — editing `src` without rebuilding tests your old code. This bites everyone once; let it bite you on purpose today.

## Build #2: the registry pipeline (Bun script)

`pnpm registry:build` → builds the CLI first, then runs [build-registry.mts](../../../apps/v4/scripts/build-registry.mts) with Bun ([apps/v4/package.json:17](../../../apps/v4/package.json#L17)). Inputs: authored bases/examples/styles. Outputs: generated `__index__` files + `public/r/**.json`. Distinguishing features: content-hash transform cache with a manual version lever ([L77-L99](../../../apps/v4/scripts/build-registry.mts#L77-L99)), CPU-derived concurrency caps ([L69-L76](../../../apps/v4/scripts/build-registry.mts#L69-L76)), and a 9-step order documented in-file ([L26-L58](../../../apps/v4/scripts/build-registry.mts#L26-L58)). This is the repo's ETL job; treat it like one (idempotent, cacheable, restartable).

## Build #3: the site (Next)

`pnpm v4:build` runs `registry:build` first, then `next build` ([apps/v4/package.json:8](../../../apps/v4/package.json#L8)) — a build-depends-on-build edge that turbo's task graph would love to own but a plain `&&` owns instead. Docs content compiles via fumadocs-mdx in `postinstall` ([L22](../../../apps/v4/package.json#L22)). Dev uses turbopack + a parallel icon watcher ([L7, L16](../../../apps/v4/package.json#L7)).

## Build #4: the workspace graph (turbo)

Root scripts fan out through turbo (`turbo run build`, `lint`, `typecheck` — [package.json:16-35](../../../package.json#L16-L35)). Mental model: turbo is *make* for package graphs — it topologically orders package tasks (yes, the same algorithm you read in [resolver.ts](../../../packages/shadcn/src/registry/resolver.ts#L622-L743) — say that out loud in an interview) and caches outputs by input hash.

## Lint/format as encoded convention

Import order is machine-enforced ([apps/v4/package.json:115-133](../../../apps/v4/package.json#L115-L133)): react → next → third-party → `@/lib` → `@/components` → relative. Prettier plugin sorts tailwind classes against the actual stylesheet ([L139-L143](../../../apps/v4/package.json#L139-L143)). Transferable point: conventions that matter get encoded in tooling; conventions in a wiki decay. Commit hygiene: commitlint with conventional config ([package.json:49-50](../../../package.json#L49-L50)).

## Versioning and release

Changesets drive the `shadcn` package version ([package.json:36-38](../../../package.json#L36-L38)); beta/next dist-tags exist ([packages/shadcn/package.json:75-77](../../../packages/shadcn/package.json#L75-L77)); a release workflow ([release.yml](../../../.github/workflows/release.yml)) publishes. The version you see (4.7.0) is a *contract number* for the argv surface and exports map — connect this to the public-interface list in [01/01-system-map](../01-codebase-cartography/01-system-map.md).

## Drills

1. Draw the full dependency chain for `pnpm test` — which builds must exist before the first vitest test can pass? (Answer spine: shadcn build → registry build → v4 dev server → integration tests; unit tests need only the first.)
2. You changed `transform-icons.ts`. List every artifact now stale (CLI dist, transform cache?, public/r?, site indexes?) and the single command that refreshes all of them.

## Interview angle

- "Monorepo tradeoffs" → workspace + turbo task graph, exports maps as internal API boundaries → [08/03 Q10](../08-interview-prep/03-api-and-data-modeling-questions.md).
- "How does caching work in your build?" → content-hash + explicit version bust ([08/01 references, and Flow 4](../01-codebase-cartography/05-key-flows.md#flow-4-registry-build-pipeline--the-background-job-of-this-repo)).
- "Why bundle a Node app?" → the three reasons above; most candidates have never thought about it.
