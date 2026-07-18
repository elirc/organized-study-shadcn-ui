# Review Katas

Eight fake PRs against this codebase. For each: read the intent and diff summary, review it (write actual comments), then compare with expected findings. Grade findings as **Blocking** (correctness/security/contract), **Important** (should fix before merge), **Optional** (style/nice-to-have). Kind, specific language matters — the sample comments model it.

---

## Kata 1: "Speed up add by parallelizing updaters"

Author intent: `add` feels slow; run all updaters concurrently.
Fake diff summary: in `addProjectComponents`, replaces the sequential awaits ([add-components.ts:116-155](../../../packages/shadcn/src/utils/add-components.ts#L116-L155)) with `await Promise.all([updateDependencies(...), updateTailwindConfig(...), updateEnvVars(...), updateFonts(...), updateFiles(...), updateCss(...)])`.
Files this resembles: the real serial chain above.
Expected findings — Blocking: destroys the CSS-last invariant (the comment at L142-143 documents it) and deps-before-files ordering; concurrent prompts (overwrite + css-vars) would interleave stdin. Important: no measurement included — is the bottleneck even here (it's usually the package-manager install)? Optional: if pursued, only fonts+env are plausibly independent — and say how you'd verify.
Good review comment:
> The sequencing here is load-bearing — see the comment at add-components.ts:142 about writing CSS last for watcher behavior. Could we get a profile first? If install dominates (my bet), parallelizing these saves ~nothing and costs the ordering guarantees.

## Kata 2: "Add retry to registry fetches"

Author intent: flaky networks; wrap `fetchRegistry` in retry(3).
Fake diff summary: in [fetcher.ts:62-65](../../../packages/shadcn/src/registry/fetcher.ts#L62-L65), loops the `fetch` up to 3 times with 1s sleeps on *any* error including 404.
Expected findings — Blocking: retrying 4xx (deterministic) triples latency on every typo'd component name and hammers registries; retry must discriminate (5xx/network only). Important: interacts with the promise cache — retries happen *inside* the cached promise (fine), but a final rejection is still cached forever (pre-existing, now more visible — link Ticket 3); no jitter/backoff. Optional: make attempts configurable; respect `Retry-After`.
Good review comment:
> Retrying 404s means every misspelled component name now takes 3+ seconds to fail. Can we gate retries on `status >= 500 || network error`? Also worth a test that a 404 fetches exactly once.

## Kata 3: "Support YAML components.json"

Author intent: allow `components.yaml`.
Fake diff summary: adds yaml parsing in `getConfig`, searches for both filenames; docs updated.
Expected findings — Blocking: `components.json` shape is a public ecosystem contract — third-party tools (and the MCP config reader, [mcp/utils.ts:13-21](../../../packages/shadcn/src/mcp/utils.ts#L13-L21)) read it; a second format bifurcates the ecosystem. This needs maintainer/RFC buy-in, not a PR ([07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md)). Important: cosmiconfig `explorer` caching ([get-config.ts](../../../packages/shadcn/src/utils/get-config.ts)) and `$schema` editor support don't translate to YAML. Optional: n/a.
Lesson: the most important review question is sometimes "should this exist?", asked kindly.

## Kata 4: "Fix flaky integration test by adding sleep"

Fake diff summary: `add.test.ts` gains `await new Promise(r => setTimeout(r, 3000))` before assertions.
Expected findings — Blocking: none technically — Important: sleeps mask root cause (what's actually async here? file writes are awaited by the CLI before exit — so the flake source is likely elsewhere: server warmup, fixture collision) and add 3s × every run forever. Ask for the flake's failure output; check `createFixtureTestDirectory` uniqueness ([helpers.ts:18-28](../../../packages/tests/src/utils/helpers.ts#L18-L28)) and whether the registry server was ready ([package.json:40](../../../package.json#L40) start-server-and-test handles this — so suspect something else). Optional: if timing is truly needed, poll with timeout, don't sleep.
Good review comment:
> Before we merge a sleep: what did the failure message say? If it's ENOENT on button.tsx, the CLI exited 0 without writing — that's a real bug we'd be hiding. Can we attach the failing run's stdout?

## Kata 5: "Add telemetry to the CLI"

Fake diff summary: posts `{command, componentNames, cwd, nodeVersion}` to an analytics endpoint on every run; no opt-out; fire-and-forget with `.catch(() => {})`.
Expected findings — Blocking: `cwd` leaks usernames/project names (PII-adjacent); no consent/opt-out (ecosystem norm: opt-out env var + loud first-run notice); silent failure hides breakage but silent *success* hides data exfiltration from reviewers — needs docs. Important: fire-and-forget can outlive command and delay exit (unref/timeout); offline penalty. Optional: batch, sample.
Lesson: privacy findings are blocking even when the code "works."

## Kata 6: "Refactor: replace Kahn's algorithm with recursive DFS"

Fake diff summary: rewrites `topologicalSortRegistryItems` ([resolver.ts:622-743](../../../packages/shadcn/src/registry/resolver.ts#L622-L743)) as DFS post-order, ~40 fewer lines; deletes the cycle-fallback block "since tests still pass."
Expected findings — Blocking: cycle behavior changed — Kahn's version *appends* cyclic leftovers ([722-740](../../../packages/shadcn/src/registry/resolver.ts#L722-L740)); naive DFS either infinite-loops or drops them; "tests still pass" means the cycle case isn't covered (check resolver.test.ts before believing it — and if it isn't, the *refactor PR* must add it). Important: recursion depth on adversarial graphs; stable-order guarantees consumed by the deepmerge downstream ([304-330](../../../packages/shadcn/src/registry/resolver.ts#L304-L330)). Optional: fewer lines is not a virtue in load-bearing graph code.
Lesson: behavior-preserving refactors must enumerate the behaviors, especially the ugly ones.

## Kata 7: "New block: pricing-01" (site/registry PR)

Fake diff summary: adds `apps/v4/registry/bases/radix/blocks/pricing-01/` with page + components, registers it in the base registry, hand-edits `registry/__index__.tsx` and a `public/r/styles/radix-nova/pricing-01.json` "so it shows up locally."
Expected findings — Blocking: hand-edited generated files ([__index__](../../../apps/v4/registry/__index__.tsx), `public/r/*`) will be overwritten/conflict next `registry:build` — regenerate instead ([apps/v4/package.json:17](../../../apps/v4/package.json#L17)). Important: block naming/category conventions (check `getAllBlocks` filtering, [blocks.ts:65-71](../../../apps/v4/lib/blocks.ts#L65-L71)); missing capture screenshots for the mobile preview path ([component-preview.tsx:36-47](../../../apps/v4/components/component-preview.tsx#L36-L47) expects `-light.png`/`-dark.png`). Optional: demo copy tone.
Lesson: in pipeline repos, "does it show up" ≠ "is it sourced correctly."

## Kata 8: "Harden isSafeTarget on Windows"

Fake diff summary: changes the drive-letter branch ([is-safe-target.ts:79-84](../../../packages/shadcn/src/utils/is-safe-target.ts#L79-L84)) to `startsWith(cwd.toLowerCase() + path.sep)`.
Expected findings — Important-but-incomplete: direction is right (closes the `C:\app` vs `C:\app2` prefix hole) but `cwd === target` case now rejects (compare the POSIX branch handling at [93-97](../../../packages/shadcn/src/utils/is-safe-target.ts#L93-L97) which allows equality); needs path.sep vs `/` normalization consistency (the function normalizes backslashes earlier at [24-27](../../../packages/shadcn/src/utils/is-safe-target.ts#L24-L27)); **needs Windows-marked tests** — this is exactly the code you don't merge on vibes. Blocking: no tests in the diff.
Good review comment:
> Nice catch on the prefix match. Two asks: mirror the `resolvedPath === normalizedRoot` equality case from the POSIX branch below, and add the `C:\app` / `C:\app2\x` pair plus the exact-equality case to is-safe-target.test.ts so this can't regress.

---

## Grading your reviews

Basic: found the headline issue in ≥5 katas. Solid: correctly *classified* blocking vs important (severity calibration is the mid-level skill) and every comment proposes a path forward, not just a complaint. Strong: in ≥3 katas you asked for evidence (profile, failing output, test) rather than asserting from authority — that habit is what makes senior reviews persuasive.
