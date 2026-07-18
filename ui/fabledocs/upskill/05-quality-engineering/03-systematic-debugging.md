# Systematic Debugging

The method: **reproduce → narrow → hypothesize → test cheaply → fix root cause → add regression coverage.** Skipping "reproduce" is the #1 junior failure; skipping "regression coverage" is the #1 mid-level failure. Below: the repo's actual debugging toolbox, then five realistic scenarios.

## The toolbox for this repo

| Tool | Use | How |
| --- | --- | --- |
| Local registry swap | Isolate CLI vs registry | `REGISTRY_URL=http://localhost:4000/r` ([constants.ts:4-5](../../../packages/shadcn/src/registry/constants.ts#L4-L5)); serve with `pnpm v4:dev` |
| Dry run | See planned changes without disk writes | `--dry-run`, `--diff [path]`, `--view [path]` ([add.ts:60-62, 277-299](../../../packages/shadcn/src/commands/add.ts#L277-L299)) |
| Built-artifact awareness | CLI bugs may be *stale build* bugs | tests run `dist/index.js` ([helpers.ts:11,40](../../../packages/tests/src/utils/helpers.ts#L40)); always `pnpm shadcn:build` after edits |
| Targeted unit test | Cheapest hypothesis test for resolver/transformer logic | `pnpm --filter=shadcn test <file pattern>` (inferred; vitest) |
| Fixture + real binary | Reproduce user reports | `createFixtureTestDirectory` ([helpers.ts:18-28](../../../packages/tests/src/utils/helpers.ts#L18-L28)) |
| Node debugger | Step the CLI | `node --inspect-brk packages/shadcn/dist/index.js add button` (inferred) |
| Typed errors | Read the class name before the message | [errors.ts](../../../packages/shadcn/src/registry/errors.ts), mapping at [fetcher.ts:95-115](../../../packages/shadcn/src/registry/fetcher.ts#L95-L115) |
| Next.js dev overlay + RSC errors | Site bugs | `pnpm v4:dev`, browser devtools; server component errors print in the *terminal*, not the browser console |

---

## Scenario 1: "`shadcn add @acme/navbar` returns 401 but my token works in curl"

Reproduction: configure `@acme` with `headers: {Authorization: "Bearer ${ACME_TOKEN}"}`; run add in a shell where `ACME_TOKEN` is unset.
First question: is the bug in the *registry server* or in *what we sent it*?
Narrowing path:
1. Check the typed error: `RegistryUnauthorizedError` means the request went out and came back 401 — server reachable, credentials wrong/absent.
2. Cheapest probe: `echo $ACME_TOKEN`. Empty → done.
3. If set: does the CLI load it? `.env` loading happens at [add.ts:71](../../../packages/shadcn/src/commands/add.ts#L71) from the project cwd — a token in your shell profile but not exported, or in the wrong `.env`, dies here.
4. If loaded: trace expansion — [`expandEnvVars`](../../../packages/shadcn/src/registry/env.ts#L1-L3) replaces unset vars with `""` and [`shouldIncludeHeader`](../../../packages/shadcn/src/registry/builder.ts#L120-L140) then *drops the header entirely*.
Useful probes: temporary `console.error(headers)` before [fetcher.ts:62](../../../packages/shadcn/src/registry/fetcher.ts#L62); or unit-test `buildHeadersFromRegistryConfig` directly.
Likely root cause: silent empty expansion (by design).
Regression test to add: builder.test.ts case — unset var ⇒ header absent *and* (post-Ticket-1) warning emitted.
Senior lesson: silent defaults convert config errors into downstream protocol errors; the fix is observability at the point of substitution, not a retry.
Interview version: narrate as "I classified the failure by error type, then walked the value backward from the request to its source, testing each hop with the cheapest available probe."

## Scenario 2: "After adding a block, the app won't compile: `Cannot find module '@/components/ui/button'`"

Reproduction: fresh vite fixture, alias configured as `~/*` in tsconfig, run `add login-01`.
First question: did the CLI write button to the wrong *place*, or write the *import* wrong?
Narrowing path:
1. `ls` the project: does `button.tsx` exist anywhere? If missing → resolution problem (registry tree lacked the dependency — check Flow 2). If present under `src/components/ui/` → import-rewrite problem.
2. Open the emitted file: what does the import actually say? `@/` unrewritten means `transformImport` didn't map your alias.
3. Check config inputs: `components.json` aliases vs tsconfig `paths` — the CLI derives mappings from both ([update-files.ts:87](../../../packages/shadcn/src/utils/updaters/update-files.ts#L87) `loadConfig`, plus [get-project-info.ts:40-44](../../../packages/shadcn/src/utils/get-project-info.ts#L40-L44) TS_CONFIG_SCHEMA).
4. Cheapest test: unit-test the transformer with your alias config — no project needed.
Likely root causes: alias in `components.json` not matching tsconfig; or `isSrcDir` detection ([get-project-info.ts:68](../../../packages/shadcn/src/utils/get-project-info.ts#L68)) mismatching your layout.
Regression test: integration fixture with `~` alias asserting emitted import text (fixture `vite-monorepo-imports` exists — [packages/tests/fixtures](../../../packages/tests/fixtures) — extend it).
Senior lesson: two sources of truth (components.json, tsconfig) require reconciliation code, and reconciliation code is where config bugs live.
Interview version: "I bisected between 'file placement' and 'file content' with one ls — each branch has a different owner."

## Scenario 3: "Docs page shows 'Component not found in registry' for a demo that exists on disk"

Reproduction: author a new demo in `apps/v4/examples/radix/`, reference `<ComponentPreview name="my-demo" />` in MDX, page renders the fallback ([component-preview.tsx:71-81](../../../apps/v4/components/component-preview.tsx#L71-L81)).
First question: is the demo missing from the *generated index*, or present-but-failing lookup?
Narrowing path:
1. Grep `examples/__index__.tsx` for `my-demo`. Missing → the registry build didn't run or didn't pick it up: rerun `pnpm registry:build` (the index is generated — Pattern 13).
2. Present → lookup keys: `getDemoComponent(name, styleName)` walks `ExamplesIndex[styleKey]` with base-name fallback ([lib/registry.ts:30-45, 67-70](../../../apps/v4/lib/registry.ts#L67-L70)). Is your `styleName` prop resolving to a key that exists?
3. Still stuck → LRU negative cache: a `null` result is cached for 5 minutes ([16-19, 136-138](../../../apps/v4/lib/registry.ts#L136-L138)) — restart dev server after fixing to skip the TTL wait.
Likely root causes: forgot the registry build; style-key mismatch; stale negative cache masking your fix.
Regression coverage: none practical for authoring mistakes — instead improve the fallback message (Ticket 13) so the *next* person narrows in one step.
Senior lesson: generated-artifact staleness and negative caching *compound* — you can fix the real bug and still see the failure. Always ask "is what I'm observing current?"
Interview version: a story about debugging *through a cache*, which interviewers love: "my fix was right, my observation was stale."

## Scenario 4: "CI is red on `pnpm test` but everything passes locally"

Reproduction: PR branch; CI log shows an integration test timeout in `add.test.ts`.
First question: environment difference or flake?
Narrowing path:
1. Read the failure *kind*: timeout at 60s ([helpers.ts:50](../../../packages/tests/src/utils/helpers.ts#L50)) usually means the CLI is **waiting on a prompt** CI can't answer — the classic regression from adding a prompt without a flag guard (Pattern 15).
2. Diff your branch for new `prompts(` calls; check each is guarded by `options.yes`/`silent`/`CI` (tests set `CI=true`, [helpers.ts:44-46](../../../packages/tests/src/utils/helpers.ts#L44-L46)).
3. Not a prompt? Check server startup: locally you may have a warm `:4000` server; CI builds registry then starts fresh ([package.json:40](../../../package.json#L40)). A missing `registry:build` output (new component not built) 404s in CI only.
4. Cheapest local reproduction: `CI=true pnpm test` after `rm -rf apps/v4/public/r` equivalent staleness (inferred).
Likely root causes: unguarded prompt; registry artifact staleness; version skew (CI pins Node 22/pnpm 9.0.6 — [test.yml:22-28](../../../.github/workflows/test.yml#L22-L28)).
Regression test: the timeout *is* the test; improve by asserting stdin-closed behavior for new prompts.
Senior lesson: "works locally" = local state is part of your test. Enumerate the state CI doesn't share (warm servers, built artifacts, env, versions) before touching code.
Interview version: textbook debugging-round narration — differential diagnosis between two environments.

## Scenario 5: "`add` installed components in a weird order and a theme's CSS variables got clobbered"

Reproduction: custom registry where item A (`registry:theme`) and item B both define `cssVars.light.primary`; installing `[B, A]` vs `[A, B]` gives different final CSS.
First question: is ordering broken in the *sort* or is the *merge* order-sensitive by design?
Narrowing path:
1. Re-read the contract: merge is last-write-wins over topologically-sorted payload, themes forced first ([resolver.ts:294-330](../../../packages/shadcn/src/registry/resolver.ts#L294-L330)). So B (non-theme) *should* override A (theme). Is observed behavior actually wrong, or just surprising?
2. Unit-test cheaply: call `resolveRegistryTree` with two local-file items (no server needed — local paths supported via [fetchRegistryLocal](../../../packages/shadcn/src/registry/fetcher.ts#L134-L167)) and inspect the returned `cssVars`.
3. If order genuinely flips between runs: suspect the cycle fallback ([722-740](../../../packages/shadcn/src/registry/resolver.ts#L722-L740)) or ambiguous dependency matching ([674-687](../../../packages/shadcn/src/registry/resolver.ts#L674-L687)) — both have "first match wins" semantics sensitive to input order.
4. Confirm with a minimal 3-item graph in `resolver.test.ts` style.
Likely root cause: user expectation vs documented-in-code precedence; or a real nondeterminism seeded by Map iteration order — the test in step 4 distinguishes them.
Regression test: pin the precedence with an explicit test named for the *rule* ("non-theme cssVars override theme cssVars").
Senior lesson: before "fixing" ordering, write down what the ordering contract *is*. If you can't find it written, that's the actual bug — encode it in a test first.
Interview version: shows the rarest skill — distinguishing "bug" from "unspecified behavior," then specifying it.

---

## Drill

Pick Scenario 2. Actually break a fixture (change its tsconfig alias), run the real CLI, and walk the narrowing path. Time yourself.
Self-grade — Basic: found the wrong import. Solid: identified which transformer/config input diverged. Strong: wrote the failing unit test *before* the fix, and the fix made it pass untouched.
