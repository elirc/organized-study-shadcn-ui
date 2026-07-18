# Observability and Operations

This is a thin module *because the system is thin on observability* — and that absence is itself worth understanding. A CLI's "production" is a stranger's laptop you'll never see; a static site's "ops" is a CDN. The observability surface is shaped by that.

## What exists

| Signal | Where | Reaches whom |
| --- | --- | --- |
| Human-facing logs | [logger.ts](../../../packages/shadcn/src/utils/logger.ts), spinners ([spinner.ts](../../../packages/shadcn/src/utils/spinner.ts)) | the user, live in their terminal |
| Operation receipts | created/updated/skipped lists ([add-components.ts:370-425](../../../packages/shadcn/src/utils/add-components.ts#L370-L425)) | the user |
| Exit codes | scattered `process.exit` | the user's shell/CI |
| Typed errors | [errors.ts](../../../packages/shadcn/src/registry/errors.ts), rendered by [handle-error.ts](../../../packages/shadcn/src/utils/handle-error.ts) | the user |
| CI signal | [workflows/](../../../.github/workflows) — test/code-check/validate-registries | maintainers, per PR |
| Site analytics | `@vercel/analytics` ([apps/v4/package.json:41](../../../apps/v4/package.json#L41)) | maintainers |
| Debug verbosity | `--silent` and (partial) debug logging | the user who asks |

## What doesn't exist (and why that's mostly right)

- **No CLI telemetry**: no crash reporting, no usage metrics. Correct for a privacy-sensitive dev tool run in strangers' repos; the cost is maintainers fly blind on real-world failures (they rely on GitHub issues as the error channel). Adding telemetry is a *product/privacy* decision, not a quick PR — see Kata 5.
- **No structured logging**: output is human prose, not JSON — fine, because the consumer is a human, not a log aggregator. If the MCP server grew, structured stderr logging would become worth it.
- **No tracing/metrics**: no spans, no counters. The system is short-lived and synchronous enough not to need them — until the MCP server or a future API tier changes that.

## "How would I know this broke?" per flow

| Flow | Failure I'd fear | How I'd currently know | Gap |
| --- | --- | --- | --- |
| add (Flow 1) | partial install after crash | user sees error + partial files; re-run converges | no post-crash state report |
| resolution (Flow 2) | wrong install order / dropped cyclic item | usually *silent* (comment-only on cycles, [resolver.ts:723](../../../packages/shadcn/src/registry/resolver.ts#L723)) | biggest observability gap — P3 in [critique](../03-architecture-and-patterns/06-architecture-critique.md) |
| auth (Flow 3) | dropped token → 401 | typed `RegistryUnauthorizedError` | doesn't say *which env var* was missing (Ticket 1) |
| build (Flow 4) | skipped invalid item | log line, build still "succeeds" | no nonzero exit / summary count |
| site preview (Flow 5) | component not in index | renders fallback text; build passes | typo invisible at build time (Ticket 13) |
| MCP (Flow 6) | hung fetch blocks agent | nothing — no timeout | needs timeout + log |

Pattern: this system's failure posture is **quiet**. Several individually-reasonable "log and continue" choices sum to a tool that can produce wrong-but-not-crashed outcomes. The operational improvement isn't a dashboard — it's converting silent degradations into visible ones (loud-mode, exit codes, named-var warnings). That's a cheaper, better fit than adding infra.

## Deploy / rollback (what "operations" means here)

- **CLI**: shipped via npm + changesets ([release.yml](../../../.github/workflows/release.yml)); rollback = publish a patch or advise `npx shadcn@<older>`. Installed code on user machines is never touched retroactively — blast radius of a bad release = *new* installs only, until fixed.
- **Registry content**: rebuilt + redeployed as static files; rollback = redeploy previous artifacts. Immutable-ish, cache-fronted.
- **Site**: Next deploy; standard platform rollback.
- **Health check**: implicit — is `/r/index.json` fetchable and schema-valid? The validate-registries workflow is the closest thing to a synthetic check.

## Drill

Design the *minimum* observability addition that would most reduce mean-time-to-diagnosis for real users, given the privacy constraint (no phone-home). Self-grade — Strong: you propose local-only improvements (a `--verbose`/`--strict` mode surfacing swallowed errors + missing env vars + skipped items, and richer error messages) rather than telemetry, and you rank them by the failure-frequency they'd illuminate. Bonus: you note that better *error messages* are the highest-leverage observability in a tool where the user is your only sensor.

Interview angle: "how do you make a system observable?" has a mature contrarian answer here — *match observability to who consumes it*; a CLI's best telemetry is a great error message. Cross-link: [03/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md), [07/03](../07-career-and-collaboration/03-maintainer-communication.md) (issues as the error channel).
