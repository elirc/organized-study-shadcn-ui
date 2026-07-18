# Security Checklist

This tool writes code into people's machines from remote sources — its threat model is closer to a package manager than a web app. Map the standard categories onto that reality, then use the pre-merge checklist.

## Threat map (category → does it apply here → where)

| Threat | Applies? | In this repo | Control / gap |
| --- | --- | --- | --- |
| Path traversal | **Yes, primary** | hostile `file.target` from registry JSON | [is-safe-target.ts](../../../packages/shadcn/src/utils/is-safe-target.ts); residual Windows prefix nuance ([R2](../09-reference/risk-register.md)) |
| Arbitrary code execution | **Yes, by design** | installed components *are* code; deps install npm packages | consent-based: dry-run/diff/view, overwrite gates, visible source; it's a supply-chain trust decision |
| Secret leakage | Yes | registry auth tokens | `${ENV}` placeholders only in committed config ([env.ts](../../../packages/shadcn/src/registry/env.ts)); values from untracked `.env`; names-not-values in items |
| SSRF | Partial | CLI fetches user/registry-specified URLs | it's a client tool run by the URL's owner — the *user* chooses registries; risk is a malicious registry redirecting, mitigated by per-URL header scoping ([context.ts](../../../packages/shadcn/src/registry/context.ts)) so tokens don't follow redirects to other hosts |
| Injection (shell) | Yes | package-manager spawns | uses execa/array-args (not string shell) — audit any new `spawn`/`exec` for interpolation |
| XSS | Site only | docs render MDX + component source | source is server-highlighted to nodes, not `dangerouslySetInnerHTML` of user input; MDX is repo-authored, not user-submitted |
| CSRF | No | no authenticated mutating web endpoints | the site is static + read-only search |
| Open redirect | Low | v0 URL handling ([builder.ts:149-162](../../../packages/shadcn/src/registry/builder.ts#L149-L162)) | validate host expectations if extending |
| Dependency risk | Yes | the CLI's own deps + what it installs for users | lockfile pinned; `add` installs registry-declared npm deps — those are *attacker-influenceable* if the registry is malicious (within the trust decision) |
| Uploads | No | — | — |
| Webhooks | No | — | — |
| Rate limiting | N/A (static CDN) | — | absent by design; a real API tier would need it |
| Cookies/sessions | No | — | — |
| ReDoS | **Watch** | many regexes (is-safe-target, fixImport, search name-building) | audit new regexes for catastrophic backtracking on attacker input; `is-safe-target` inputs are attacker-controlled |

## The one-paragraph model to recite

*"shadcn is a code-distribution client. The untrusted input is registry data (JSON: file targets, contents, npm dependency names, env-var names); the protected asset is the user's filesystem and secrets. Its core control is path-traversal defense before any write; its unavoidable residual risk is that installing a component means running a stranger's code, which the tool surfaces (dry-run, visible source) but cannot eliminate — the same trust decision as adding any npm dependency. Auth flows outbound (the client authenticates to registries) with per-URL credential scoping."*

## Pre-merge security checklist (for any PR here)

- [ ] New file-write path calls `isSafeTarget` on every target *before* writing (grep the callers — currently one; new writers must join it).
- [ ] No new prompt without a `--yes`/`silent`/CI bypass (CI-hang is also availability).
- [ ] No secret value logged; error messages don't echo tokens/headers ([fetcher.ts:70-92](../../../packages/shadcn/src/registry/fetcher.ts#L70-L92) logs server *detail*, never request headers — keep it that way).
- [ ] New `spawn`/`exec` uses array args, never string interpolation of user/registry data.
- [ ] New regex fed attacker-controlled input reviewed for backtracking; anchored where possible.
- [ ] New env-var reads: is a silent empty default safe here, or should it warn? (compare `REGISTRY_URL` good-default vs `${TOKEN}` bad-silent — [08/01 Q10](../08-interview-prep/01-js-ts-node-deep-dive.md#q10)).
- [ ] Remote data parsed with a schema before use; no `as` casts on network payloads.
- [ ] New registry-config field can't smuggle a URL/host bypassing header scoping.
- [ ] Auth headers still keyed per exact URL (redirects/deps don't inherit them).
- [ ] Generated/committed schema copies updated together if item shape changed.

## Drills

1. Write 8 hostile `target` strings (encoded traversal, null byte, drive letter, control char, `~/..`, `[...]` abuse, absolute-inside-cwd, sibling-prefix) and trace which line of [is-safe-target.ts](../../../packages/shadcn/src/utils/is-safe-target.ts) rejects each — flag any that slip through (the sibling-prefix one on Windows is the known candidate).
2. Red-team a malicious `@evil` registry: list every field of a registry item you'd weaponize and the control that stops each. Cross-check [03/03 drill](../03-architecture-and-patterns/03-validation-auth-and-permissions.md).

Interview angle: "walk me through securing a tool that runs untrusted input" and "path traversal defense" — you can cite a layered implementation *and* a residual weakness, which reads as senior. Feeds [08/03 Q8](../08-interview-prep/03-api-and-data-modeling-questions.md) and [08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md).
