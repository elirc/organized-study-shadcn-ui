# Verification Log

Running log of what was inspected while authoring this curriculum. Date: 2026-07-11. All inspection was static (file reads); no install or build was run in this environment, so every command in the curriculum is marked **inferred** unless noted. The repo has **no git commits** (`git log` fails: "branch 'main' does not have any commits yet"), so no history-based claims are made anywhere.

## Commands run

| Command | Result |
| --- | --- |
| `ls` at repo root, `apps/`, `packages/`, `templates/`, `scripts/` | Verified workspace layout: `apps/v4`, `packages/shadcn`, `packages/tests`, 10 templates |
| `git log --oneline -5` | Fails — no commits exist in this clone |
| `wc -l` over `packages/shadcn/src/**` and key app files | Line counts used to size anchors (e.g. `resolver.ts` = 743 lines, `update-files.ts` = 1130, `init.ts` = 1017, `build-registry.mts` = 1344) |
| `ls .github/workflows` | 6 workflows: code-check, issue-stale, prerelease-comment, release, signed-commits, test, validate-registries |

## Files read in full

- `package.json` (root), `apps/v4/package.json`, `packages/shadcn/package.json`
- `packages/shadcn/src/index.ts` (CLI entry, 53 lines)
- `packages/shadcn/src/commands/add.ts` (375 lines), `commands/build.ts` (100 lines)
- `packages/shadcn/src/utils/add-components.ts` (463 lines)
- `packages/shadcn/src/registry/resolver.ts` (743 lines), `fetcher.ts` (167), `builder.ts` (162), `config.ts` (37), `env.ts` (15), `parser.ts` (24), `context.ts` (24), `namespaces.ts` (63), `search.ts` (174), `api.ts` (343), `constants.ts` (184), `schema.ts` (317)
- `packages/shadcn/src/utils/is-safe-target.ts` (98), `utils/updaters/update-env-vars.ts` (108), `utils/transformers/index.ts` (72)
- `packages/shadcn/src/mcp/utils.ts` (132)
- `apps/v4/lib/blocks.ts` (72), `apps/v4/lib/registry.ts` (333)
- `apps/v4/registry/new-york-v4/ui/button.tsx` (64)
- `apps/v4/components/component-preview.tsx` (127), `component-preview-tabs.tsx` (267)
- `apps/v4/app/api/search/route.ts` (5)
- `packages/tests/src/utils/helpers.ts` (115)
- `.github/workflows/test.yml` (48)

## Files read partially (anchors limited to read ranges)

- `packages/shadcn/src/commands/init.ts` — lines 1–120 (imports, `initOptionsSchema`, `applyInitUrlOptions`)
- `packages/shadcn/src/utils/updaters/update-files.ts` — lines 1–120 (imports, `updateFiles` signature and setup)
- `packages/shadcn/src/utils/get-project-info.ts` — lines 1–130 (`ProjectInfo` type, framework detection)
- `packages/shadcn/src/mcp/index.ts` — lines 1–120 (server setup, first five tool declarations)
- `apps/v4/scripts/build-registry.mts` — lines 1–150 (pipeline doc comment, style combinations, concurrency constants, transform cache)
- `apps/v4/app/(app)/docs/[[...slug]]/page.tsx` — lines 1–100 (static rendering config, metadata, page body)
- `packages/tests/src/tests/add.test.ts` — lines 1–80 (test setup and first four cases)

## Uncertainties and open items

- **All install/build/test commands are inferred** from `package.json` scripts and CI workflow YAML; none were executed here. The CI workflow (`.github/workflows/test.yml:48`) runs `pnpm test`, so that path is exercised upstream.
- `packages/shadcn/src/commands/apply.ts` (597 lines), `diff.ts`, `migrate.ts`, `preset.ts`, and most transformer implementations were **not** read line-by-line. Claims about them are kept general and unanchored, or flagged inline.
- The **built-in-registry override contradiction** (comment at `packages/shadcn/src/registry/constants.ts:42` vs spread order at `builder.ts:36` and `api.ts:153-159`) is reported as *investigate*, not as a bug — the override may be intentional for testing/self-hosting.
- The **Windows drive-letter prefix check** in `is-safe-target.ts:79-84` is flagged as *possible risk* (sibling-directory prefix match); not confirmed exploitable end-to-end because upstream target resolution wasn't traced on Windows.
- The `fetchRegistry` promise cache retaining rejected promises (`fetcher.ts:45-51,121-124`) matters mainly for long-lived processes (MCP server); impact in the short-lived CLI is negligible. Not confirmed as a user-visible bug.
- Areas not covered: `apps/v4` charts/colors/create routes in depth, `packages/shadcn/src/migrations/`, `src/preset/` internals, `templates/*` contents beyond directory names, `scripts/sync-templates.sh` behavior.

## Anchor-checking discipline

Every `path:line` anchor in this curriculum was written with the file open at that range during authoring. If you find a drifted anchor (this repo moves fast), the file path is still your map — search the symbol name.

## Refinement pass (2026-10-07)

Static only; nothing installed or run. All 1,147 relative links and 1,218 line-anchored citations in `fabledocs/` were resolved by script against this snapshot: every target exists and every anchor is within its file's length. I re-read R2 (`is-safe-target.ts` L77-L85: the Windows branch is `startsWith(cwd)` with no separator) and R3 (`fetcher.ts` L45-L51 and L121-L124: the promise is cached before it settles and never evicted). Both match the register. R9 now carries concrete evidence: the fetch cache key is the URL alone (L42-L47), and per-call auth headers are read inside the cached promise (L52-L60).
