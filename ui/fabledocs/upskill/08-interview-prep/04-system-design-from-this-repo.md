# System Design From This Repo

The exercise: **"Design a component distribution system — developers publish UI components; other developers install them into arbitrary projects with one command."** You are reverse-engineering shadcn/ui at the whiteboard. Every step shows what this repo actually chose (with anchors), the alternative, and what junior/mid/senior answers sound like. Cross-reference: [architecture critique](../03-architecture-and-patterns/06-architecture-critique.md).

## Step 1 — Requirements (5 min)

Functional: publish components with dependencies; install adapting to the target project (TS paths, framework, styling); versioned styles/themes; discovery/search; private registries with auth.
Non-functional: installs must never corrupt a user project (**the** invariant); registry reads at massive scale, publishes are rare (read/write ratio ≈ 10⁶:1); zero-ish operating cost; third parties can self-host.

- Junior answer: jumps to "React app + Express + Postgres."
- Mid answer: asks who writes vs reads, spots the read-dominance, asks "what does 'install' mean — npm dep or source copy?"
- Senior answer: identifies the *product* decision first — source-copy ownership vs dependency — because it drives the whole architecture. This repo chose source-copy (Pattern 11 in the [catalog](../03-architecture-and-patterns/05-pattern-catalog.md)).

## Step 2 — API sketch (10 min)

What this repo chose: **no API server.** The registry is static JSON at templated paths — `{REGISTRY_URL}/styles/{style}/{name}.json` ([constants.ts:43-45](../../../packages/shadcn/src/registry/constants.ts#L43-L45)), an index at `index.json` ([api.ts:162-171](../../../packages/shadcn/src/registry/api.ts#L162-L171)), registries directory at `registries.json` ([api.ts:284-304](../../../packages/shadcn/src/registry/api.ts#L284-L304)). Versioning is reserved via the `Accept: application/vnd.shadcn.v1+json` media type ([fetcher.ts:54](../../../packages/shadcn/src/registry/fetcher.ts#L54)). Third-party registries are just *other base URLs* with the same shape, declared in user config with `${ENV}` auth ([builder.ts:21-96](../../../packages/shadcn/src/registry/builder.ts#L21-L96)).

Alternative: a REST API (`GET /components/:name`) with a database. Stronger when you need per-request auth, analytics, or server-side search; strictly worse on cost, latency (CDN edge vs origin), and availability.

- Junior: designs CRUD endpoints reflexively.
- Mid: proposes static files, notes the CDN win, keeps a versioned media type for evolution.
- Senior: also names what static *forecloses* — no per-user authorization, no rate limiting at the app layer, no fine-grained deprecation telemetry — and where the design already hedges (namespaced third-party registries carry headers, so *private* registries do run servers; the public one doesn't. Two tiers, one client).

## Step 3 — Data model (10 min)

What this repo chose: one document type, `registryItem` ([schema.ts:158-207](../../../packages/shadcn/src/registry/schema.ts#L158-L207)): name, type (14-value enum, [81-98](../../../packages/shadcn/src/registry/schema.ts#L81-L98)), files (with per-file `target` rules via discriminated union, [100-114](../../../packages/shadcn/src/registry/schema.ts#L100-L114)), npm `dependencies`, `registryDependencies` (the graph edges), `cssVars`, `css`, `envVars`, `docs`. The install-time "join" is done client-side: recursive resolution + topological sort ([resolver.ts:124-364, 622-743](../../../packages/shadcn/src/registry/resolver.ts#L622-L743)).

Alternative: normalized DB tables (components, versions, files, edges) with the server resolving the graph. Needed if graphs get deep or payloads big; here graphs are shallow (2-3 levels) and items are small, so client-side resolution with a promise-cache ([fetcher.ts:24-51](../../../packages/shadcn/src/registry/fetcher.ts#L24-L51)) is fine.

- Junior: tables with foreign keys, forgets the dependency graph entirely.
- Mid: models `registryDependencies` explicitly and says the word **topological sort**; notes cross-registry identity needs more than a name (this repo hashes name+source, [resolver.ts:578-590](../../../packages/shadcn/src/registry/resolver.ts#L578-L590)).
- Senior: raises consistency: items are denormalized per style (button exists once per style directory), so a fix must be re-published to all styles — acceptable because a *build pipeline* (not humans) writes them ([build-registry.mts:26-58](../../../apps/v4/scripts/build-registry.mts#L26-L58)). Denormalization is safe when a machine owns the writes.

## Step 4 — The install path (15 min — spend the most time here)

What this repo chose, in order (Flow 1 of [key flows](../01-codebase-cartography/05-key-flows.md)): validate flags (zod) → load env → read/repair project config → resolve graph → **validate every target path** ([is-safe-target.ts](../../../packages/shadcn/src/utils/is-safe-target.ts), [add-components.ts:447-462](../../../packages/shadcn/src/utils/add-components.ts#L447-L462)) → run updaters in dependency-safe order → AST-transform each file to fit the project ([transformers/index.ts:43-72](../../../packages/shadcn/src/utils/transformers/index.ts#L43-L72)) → write CSS last ([add-components.ts:142-155](../../../packages/shadcn/src/utils/add-components.ts#L142-L155)).

The security framing to say out loud: *the registry is untrusted input; the user's filesystem is the protected resource.* Path validation, overwrite prompts, and dry-run ([add.ts:277-299](../../../packages/shadcn/src/commands/add.ts#L277-L299)) are the authorization story.

- Junior: "download the file and save it."
- Mid: adds transformation to project conventions, idempotency (re-running add shouldn't duplicate — see the [.env merge](../01-codebase-cartography/05-key-flows.md#flow-8-env-merge--the-persistence-with-a-merge-policy-flow)), and overwrite protection.
- Senior: raises **atomicity** — this design has no transaction: a crash mid-install leaves a partial state (deps installed, files half-written). Mitigations to propose: staging dir + move, or a manifest/journal enabling resume. Then note what the repo actually does: `init` keeps file backups ([init.ts:28-33](../../../packages/shadcn/src/commands/init.ts#L28-L33)), `add` accepts the risk. Naming an accepted risk *as accepted* is the senior move.

## Step 5 — Scaling and evolution (10 min)

Traffic: reads are CDN-cached static files — effectively infinite scale, near-zero cost. The bottleneck moves to **publish latency** (full pipeline rebuild) and **search**.

Search today: client fetches whole indexes and fuzzy-matches in memory ([search.ts:8-62, 96-104](../../../packages/shadcn/src/registry/search.ts#L96-L104)); fine at hundreds of items.

- Junior: "add Redis."
- Mid: identifies search as the first thing to outgrow static; proposes a prebuilt search index artifact (the docs site already does this — fumadocs builds a static search index served at [app/api/search/route.ts](../../../apps/v4/app/api/search/route.ts)).
- Senior: sketches the growth path in tiers — (1) static index artifact, (2) edge function over the artifact, (3) real search service — and ties each tier to the signal that justifies it. Also names the org-scaling risk: the schema is duplicated as hand-synced JSON Schema ([schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4)) — codegen it before ecosystem drift hurts.

## Variation prompts (practice each for 5 minutes aloud)

1. **Add multi-tenancy** (per-team private components): registries-as-namespaces already exist ([parser.ts](../../../packages/shadcn/src/registry/parser.ts)); what changes is auth — per-URL headers ([context.ts](../../../packages/shadcn/src/registry/context.ts)) generalize to token exchange. Where does the token live in CI?
2. **Add real-time** (component updated → subscribers notified): static files can't push. Options: RSS-style feed the CLI polls on `diff`, or a webhook service — who hosts it, and does it violate the zero-server principle?
3. **10× item count** (100k items): index.json no longer fits in one fetch; you need sharded indexes or server-side search; the in-memory fuzzysort dies first.
4. **Install analytics**: fundamentally incompatible with pure CDN — cheapest honest answer is a beacon endpoint, and now you own a server and a privacy policy.
5. **Rollback a bad publish**: artifacts are immutable-ish files; describe blue/green registry directories or versioned paths, and what `diff` shows users afterward.

## Scoring yourself

Strong performance = at each step you (a) stated the repo's actual choice, (b) gave one credible alternative, (c) named the tradeoff in one sentence, (d) picked one and moved on. Rambling through five alternatives without choosing is the most common mid-level failure; the second most common is never mentioning failure modes (partial install, poisoned cache, missing env token) unprompted.
