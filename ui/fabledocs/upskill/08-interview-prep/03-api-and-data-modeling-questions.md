# API and Data-Modeling Question Cards

Thirteen cards. This repo has no REST CRUD server, which is a *feature* for interview prep — it forces you to discuss API/data concepts through unusual-but-real implementations (a static-file "API", a document schema, client-side resolution), which is far more memorable than another `/users/:id` example. ≥60% anchored.

---

## Q1: Design the API for a component distribution system.

Round: API/system design
Anchor: [constants.ts:43-45](../../../packages/shadcn/src/registry/constants.ts#L43-L45) (URL templates), [api.ts:162-207](../../../packages/shadcn/src/registry/api.ts#L162-L207) (index/styles/colors endpoints).
Junior: REST CRUD endpoints.
Mid: recognizes read-dominance → static files at templated paths, no server; a versioned media type for evolution ([fetcher.ts:54](../../../packages/shadcn/src/registry/fetcher.ts#L54)).
Senior: names what static forecloses (auth, analytics, rate limiting) and the two-tier hedge (private registries *do* run servers). Full treatment in [04](04-system-design-from-this-repo.md).
Follow-up: "add per-user private components."

## Q2: How do you version a JSON contract consumed by third parties?

Round: API/data
Anchor: strict config vs passthrough items ([schema.ts:28-62](../../../packages/shadcn/src/registry/schema.ts#L28-L62) vs [resolver.ts:112-120](../../../packages/shadcn/src/registry/resolver.ts#L112-L120)); Accept media type ([fetcher.ts:54](../../../packages/shadcn/src/registry/fetcher.ts#L54)); `$schema` stamping ([build.ts:59-61](../../../packages/shadcn/src/commands/build.ts#L59-L61)).
Junior: "add a version field."
Mid: additive-optional changes for forward compat; strict for human config (typo protection), tolerant for machine payloads (forward compat); media type reserves a v2 escape.
Senior: the migration playbook (optional → dual-write → require) and blast radius (new installs only); the schema-duplication risk as the real threat ([schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4)).
Follow-up: "add a required field without breaking anyone" → [06 Kata 6](../06-contribution-practice/04-refactor-and-design-katas.md).

## Q3: How do you validate untrusted request/response data?

Round: API/data
Anchor: parse at every boundary — [resolver.ts:80-104](../../../packages/shadcn/src/registry/resolver.ts#L80-L104), [fetcher.ts:146-149](../../../packages/shadcn/src/registry/fetcher.ts#L146-L149).
Junior: "check the fields."
Mid: schema-parse at trust boundaries turning `unknown` into typed-or-error; `safeParse` when you want to skip-not-throw ([build.ts:72-80](../../../packages/shadcn/src/commands/build.ts#L72-L80)).
Senior: "validate at ownership changes, once each," not everywhere; distinguishes item-shape vs merged-tree validation (two different schemas).
Follow-up: "parse vs validate?" (parse returns typed data; validate returns a boolean and loses info).

## Q4: Model this domain — document store vs relational.

Round: data modeling
Anchor: registry item document ([schema.ts:158-191](../../../packages/shadcn/src/registry/schema.ts#L158-L191)); `registryDependencies` as edges; client-side resolution ([resolver.ts:124-364](../../../packages/shadcn/src/registry/resolver.ts#L124-L364)).
Junior: tables + FKs, forgets the graph.
Mid: documents fit here (self-contained items, shallow graphs resolved at read); models the dependency edges explicitly.
Senior: referential integrity checked at read not write (the decentralization cost); denormalized-per-style safe because a build pipeline is the sole writer.
Follow-up: "where would relational win?" (deep graphs, server-side joins, transactional multi-item updates).

## Q5: Design dependency resolution with cycles.

Round: API/data / algorithms
Anchor: [resolver.ts:622-743](../../../packages/shadcn/src/registry/resolver.ts#L622-L743) (Kahn's), cycle fallback [722-740](../../../packages/shadcn/src/registry/resolver.ts#L722-L740).
Junior: recursive install.
Mid: build graph, topological sort, install in order; detect cycles.
Senior: cycle *policy* (append leftovers vs fail — availability over strictness); multi-source identity via hashing ([578-590](../../../packages/shadcn/src/registry/resolver.ts#L578-L590)); the theme-first re-sort as a domain constraint on top of topo order.
Follow-up: "two registries both define `button`?" (name+source hash keeps them distinct).

## Q6: How should an API paginate, and why does it matter for machine clients?

Round: API/data
Anchor: [search.ts:47-62](../../../packages/shadcn/src/registry/search.ts#L47-L62), MCP hint [mcp/utils.ts:63-76](../../../packages/shadcn/src/mcp/utils.ts#L63-L76).
Junior: "limit and offset."
Mid: offset/limit with a `hasMore` + next-offset hint; for MCP the pagination hint is part of the *contract* that teaches the agent to paginate.
Senior: offset pagination's weakness (drift on mutating data) vs cursor; here data is static so offset is fine — matching the technique to the data's mutability.
Follow-up: "when cursor over offset?" (large, frequently-changing datasets).

## Q7: Where do secrets belong in a client that calls authenticated APIs?

Round: API/security
Anchor: [env.ts](../../../packages/shadcn/src/registry/env.ts), [builder.ts:78-96](../../../packages/shadcn/src/registry/builder.ts#L78-L96), per-URL scoping [context.ts:16-20](../../../packages/shadcn/src/registry/context.ts#L16-L20).
Junior: "in a config file."
Mid: committed config holds `${PLACEHOLDER}`s; values from untracked env; headers scoped per exact URL so a token never rides another host's request.
Senior: silent empty-expansion failure mode ([env.ts:2](../../../packages/shadcn/src/registry/env.ts#L2)); least-privilege on outbound calls; redirects mustn't inherit auth.
Follow-up: "token in CI?" (secret store → env, same shape).

## Q8: This system has no user auth — what's the authorization model?

Round: API/security
Anchor: [is-safe-target.ts](../../../packages/shadcn/src/utils/is-safe-target.ts) at [add-components.ts:447-462](../../../packages/shadcn/src/utils/add-components.ts#L447-L462).
Junior: "there's no auth."
Mid: inverted model — the CLI authenticates *to* registries; the thing being *authorized* is the user's filesystem against hostile registry data (path-traversal defense).
Senior: maps it to the web-app class it resembles (SSRF/upload/path handling); names the accepted-by-design residual (installing code = running a stranger's code) and its consent mitigations.
Follow-up: "IDOR here?" (doesn't apply — say so and pivot; that's the strong move — [03/03](../03-architecture-and-patterns/03-validation-auth-and-permissions.md)).

## Q9: How do you cache API responses safely?

Round: API/data
Anchor: promise cache [fetcher.ts:24-51](../../../packages/shadcn/src/registry/fetcher.ts#L24-L51); LRU with TTL [lib/registry.ts:16-19](../../../apps/v4/lib/registry.ts#L16-L19).
Junior: "store the response."
Mid: two flavors here — promise-cache for concurrent dedup (short-lived CLI), LRU+TTL for the site; each fits its lifetime.
Senior: the rejected-promise-retention bug and missing eviction/TTL in the CLI cache ([Pattern 3](../03-architecture-and-patterns/05-pattern-catalog.md)); negative caching in the LRU ([lib/registry.ts:136-138](../../../apps/v4/lib/registry.ts#L136-L138)) and its staleness tradeoff.
Follow-up: "cache invalidation strategy?" (TTL vs version-bust — the build pipeline uses explicit version constants, [build-registry.mts:77](../../../apps/v4/scripts/build-registry.mts#L77)).

## Q10: Monorepo API boundaries — how do packages expose contracts to each other?

Round: API/architecture
Anchor: exports map [packages/shadcn/package.json:30-62](../../../packages/shadcn/package.json#L30-L62); site consumes `shadcn/schema` [blocks.ts:3](../../../apps/v4/lib/blocks.ts#L3).
Junior: "import from the other folder."
Mid: subpath exports define the *public* surface; deep imports are blocked; the CLI is simultaneously a binary and a library and its export map is a semver commitment.
Senior: internal-API-as-contract discipline (no `../../src/` reaching); the risk if you break `./schema` (third-party tooling).
Follow-up: "how does turbo know build order?" (task graph = topo sort, same algo as the resolver).

## Q11: Design an API for AI-agent consumers.

Round: API/design
Anchor: [mcp/index.ts:33-120](../../../packages/shadcn/src/mcp/index.ts#L33-L120), delegation [mcp/utils.ts:8-11](../../../packages/shadcn/src/mcp/utils.ts#L8-L11).
Junior: "REST endpoints the AI calls."
Mid: schema-declared tool inputs (zod→JSON Schema), self-describing pagination, and *descriptions as documentation the model reads*; the server stays read-only and delegates side effects to the CLI.
Senior: tool descriptions are prompt engineering — changing a description changes agent behavior (junior Ticket 12); delegating writes shrinks the trust surface.
Follow-up: "why not let the MCP server install directly?" (trust/side-effect isolation).

## Q12: How do you handle partial failure in a multi-step API operation?

Round: API/reliability
Anchor: three policies — fail-batch ([fetcher.ts:40-128](../../../packages/shadcn/src/registry/fetcher.ts#L40-L128)), degrade-quiet ([resolver.ts:464-467](../../../packages/shadcn/src/registry/resolver.ts#L464-L467)), skip-report ([build.ts:72-80](../../../packages/shadcn/src/commands/build.ts#L72-L80)).
Junior: "try/catch."
Mid: match policy to consequence — half a dependency set is worse than none (fail); an optional branch shouldn't kill resolution (degrade).
Senior: no transaction → ordering + idempotency + compensation (init backups) substitute; the failure posture leans quiet, which is the observability gap ([05/06](../05-quality-engineering/06-observability-and-operations.md)).
Follow-up: "make add atomic" → [06 Project 3](../06-contribution-practice/03-senior-build-projects.md).

## Q13: What's idempotency and where does it appear outside HTTP?

Round: API/data
Anchor: [update-env-vars.ts:61-81](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L61-L81) (add-only, skip-if-none-new); file skip-if-identical ([update-files.ts](../../../packages/shadcn/src/utils/updaters/update-files.ts)).
Junior: "PUT is idempotent."
Mid: re-running produces the same state — the env updater adds only new keys and skips writing when nothing's new, so `add` twice = `add` once.
Senior: idempotency as a *recovery* mechanism (re-run after partial failure) substituting for transactions; the exact function enforcing it (`getNewEnvKeys`).
Follow-up: "how would you test it?" ([05/02 Recipe 4](../05-quality-engineering/02-writing-tests-here.md)).

---

Drill: Q2, Q4, Q8 are the highest-signal (versioning, modeling, the inverted-auth pivot). Whiteboard each for 5 minutes. Self-grade — Strong: you led with the repo's real choice, gave one alternative, named the tradeoff, and — for Q8 — pivoted gracefully when the standard IDOR framing didn't fit.
