# Side Effects, Async, and Reliability

No queues, no cron, no webhooks — and that absence is itself the lesson: this repo achieves reliability with **ordering, idempotency, and consent** instead of infrastructure. Learn to see side effects as an inventory with policies, and you can review any system, queued or not.

## Side-effect inventory (CLI, one `add` run)

| Side effect | Where | Policy | Repeat-safe? |
| --- | --- | --- | --- |
| npm/pnpm/yarn/bun install | [update-dependencies.ts](../../../packages/shadcn/src/utils/updaters/update-dependencies.ts) | package manager detected from lockfiles ([get-package-manager.ts](../../../packages/shadcn/src/utils/get-package-manager.ts)) | yes (pm-level idempotency) |
| tailwind config mutation | [update-tailwind-config.ts](../../../packages/shadcn/src/utils/updaters/update-tailwind-config.ts) (540 lines of AST merge) | merge, not overwrite | intended yes |
| `.env` merge | [update-env-vars.ts:61-97](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L61-L97) | add-only; skip write when no new keys | **yes — the model citizen** |
| font layout edits | [update-fonts.ts](../../../packages/shadcn/src/utils/updaters/update-fonts.ts) | framework-aware (next/font vs fontsource) | intended yes |
| component file writes | [update-files.ts](../../../packages/shadcn/src/utils/updaters/update-files.ts) | skip-if-identical, prompt/flag for overwrite | yes, by comparison ([compare.ts](../../../packages/shadcn/src/utils/compare.ts)) |
| CSS write | [update-css.ts](../../../packages/shadcn/src/utils/updaters/update-css.ts) | **deliberately last** ([add-components.ts:142-155](../../../packages/shadcn/src/utils/add-components.ts#L142-L155)) | prompt-gated for var overwrites |
| stdout/spinners | [spinner.ts](../../../packages/shadcn/src/utils/spinner.ts), logger | silent-flag aware | n/a |
| process exit | scattered | exit codes = contract | n/a |

The ordering is a **reliability mechanism**: dependencies exist before code referencing them; CSS lands after files so a watcher rebuild sees a complete state. When you can't have transactions, you sequence for *observable consistency* — that's the sentence to say in interviews.

## Failure-handling policies (three different ones, on purpose)

1. **Fail whole batch**: `Promise.all` in the fetcher — any registry 404 fails the fetch group ([fetcher.ts:40-128](../../../packages/shadcn/src/registry/fetcher.ts#L40-L128)). Correct: installing half a dependency set is worse than none.
2. **Degrade quietly**: recursive dependency discovery swallows per-item fetch errors ([resolver.ts:464-467](../../../packages/shadcn/src/registry/resolver.ts#L464-L467)) — a broken optional branch shouldn't kill resolution. Cost: silent partial data (flagged in [risk register](../09-reference/risk-register.md) R5).
3. **Skip and report**: publisher build skips invalid items with a log ([build.ts:72-80](../../../packages/shadcn/src/commands/build.ts#L72-L80)).

The skill is not picking a favorite; it's *matching policy to consequence* and being able to defend each.

## Retries, timeouts, backpressure — mostly absent, and whether that's fine

- **No retry** on registry fetches; no request timeout visible in [fetcher.ts](../../../packages/shadcn/src/registry/fetcher.ts) (node-fetch default = none) → a hung CDN connection hangs the CLI. Mitigation in tests only (execa 60s, [helpers.ts:50](../../../packages/tests/src/utils/helpers.ts#L50)). Interview-ready judgment: for an interactive CLI, ctrl-C is the user's retry button — *acceptable*; for the MCP server, a hung tool call blocks an agent — *worth fixing*. Same code, two verdicts, because reliability requirements attach to *callers*.
- **Backpressure**: only where volume exists — the build pipeline's concurrency caps ([build-registry.mts:69-76](../../../apps/v4/scripts/build-registry.mts#L69-L76)).
- **Caching as reliability**: promise cache prevents duplicate fetch storms ([fetcher.ts:24-51](../../../packages/shadcn/src/registry/fetcher.ts#L24-L51)); rejected-promise retention is the known wart (Pattern 3).

## Compensation instead of rollback

`init` backs up files it might destroy and restores on failure ([file-helper.ts](../../../packages/shadcn/src/utils/file-helper.ts) — `createFileBackup`/`restoreFileBackup`/`FILE_BACKUP_SUFFIX`, consumed at [init.ts:28-33](../../../packages/shadcn/src/commands/init.ts#L28-L33)). `add` has no equivalent — crash mid-install leaves partial state, recovered by *re-running* (idempotency as recovery). Outbox/saga vocabulary mapping: backups ≈ compensation logs; re-run-to-converge ≈ at-least-once with idempotent consumers. Use those words; they're the same shapes at different scales.

## Failure visibility

Every updater returns a receipt (created/updated/skipped lists — [add-components.ts:198-425](../../../packages/shadcn/src/utils/add-components.ts#L370-L425) aggregates and prints them). Silent success is treated as a bug in this codebase's UX; copy that standard.

## Drills

1. Write the failure matrix for `add login-01`: for each inventory row above, "what does the user see if this step throws?" Which steps leave the project *broken* vs merely *incomplete*? Self-grade — Strong: identifies that a transformer exception after deps-install is the worst spot (deps changed, no files), and proposes moving dependency install *after* file staging as a redesign, with its tradeoff (imports referencing missing packages during the window).
2. Design (paper) a `--transaction` mode: stage writes to temp dir, fsync, atomic move per file, journal for resume. What can't be staged? (Package-manager installs.) What does that tell you about why the feature doesn't exist?

Interview angle: "How do you make an operation reliable without a transaction?" → ordering + idempotency + receipts + compensation, all anchored. Also feeds the debugging round ([08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md)) and STAR story S7 ([08/06](../08-interview-prep/06-behavioral-star-stories.md)).
