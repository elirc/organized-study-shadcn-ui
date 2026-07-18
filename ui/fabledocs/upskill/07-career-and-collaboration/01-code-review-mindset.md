# Code Review Mindset

## The five layers (review in this order; stop early only if a lower layer blocks)

1. **Does it work?** — does the change do what it claims? (Run it, read the test.)
2. **Is it correct?** — edge cases, hostile input, concurrency, the *unhappy* paths.
3. **Will it stay correct?** — are the invariants it depends on enforced, or just currently-true?
4. **Does it fit?** — matches the codebase's patterns, boundaries, naming, altitude.
5. **Is it kind to the next maintainer?** — readable, tested, the *why* captured where the code can't show it.

Juniors review at layer 1 and stop. Mid-levels reach layer 3. Seniors live at 3-5 and can tell which layer a given comment belongs to (a nit at layer 5 shouldn't block a merge; a missing target-check at layer 2 must).

## Repo-specific review checklist

Correctness/security (blocking):
- [ ] New file-write path validates targets (`isSafeTarget`) *before* writing.
- [ ] Remote/JSON data is `.parse`d against a schema, not `as`-cast ([resolver.ts:80-104](../../../packages/shadcn/src/registry/resolver.ts#L80-L104) is the standard to match).
- [ ] New prompt has a non-interactive bypass (`yes`/`silent`/CI) — else CI hangs.
- [ ] Side-effect ordering preserved (deps before files, CSS last — [add-components.ts:142-155](../../../packages/shadcn/src/utils/add-components.ts#L142-L155)).
- [ ] No secret value logged; errors surface server `detail`, never request headers.
- [ ] New module-level mutable state? Flag it against the MCP long-lived-process concern.

Fit (important):
- [ ] Updaters stay network-free (watch for the boundary leak of Kata 1).
- [ ] Generated files (`__index__`, `public/r`) not hand-edited — regenerated.
- [ ] Public surface (argv, `registryItemSchema`, exports map, `components.json`) unchanged unless the PR is explicitly about that, with an RFC.
- [ ] Errors use the typed hierarchy ([errors.ts](../../../packages/shadcn/src/registry/errors.ts)), not bare `Error`.
- [ ] Tests at the *lowest* layer that observes the change ([05/01](../05-quality-engineering/01-testing-strategy.md)).

Kindness (optional, non-blocking):
- [ ] Comments explain *why*, not *what*; the codebase's honest TODOs ([schema.ts:77-78](../../../packages/shadcn/src/registry/schema.ts#L77-L78)) model this.
- [ ] Diff is minimal; no drive-by reformatting mixed with logic.

## Example comments (tone matters as much as content)

Blocking, kind:
> This writes to `file.target` without going through `isSafeTarget` — a malicious registry could target `../../`. Could you route it through the check at add-components.ts:456 before the write? Happy to pair on it.

Important, specific:
> The serial ordering here matters (CSS last, per the comment at add-components.ts:142). Parallelizing would break the single-rebuild guarantee — was that intentional? A profile would tell us if there's even a win.

Optional, clearly labeled:
> nit (non-blocking): `result` shadows the outer `result` at build.ts:44 — a rename would spare the next reader a double-take.

Asking for evidence instead of asserting:
> Before we merge the sleep — what did the failing run print? If it's ENOENT on the component, we might be hiding a real exit-without-write bug.

## What makes review *persuasive*

- Cite the anchor. "See add-components.ts:142" beats "I think ordering matters."
- Ask for the test/profile rather than claiming from authority.
- Separate severity from preference explicitly ("blocking" vs "nit").
- Offer a path forward, not just a problem.
- Assume competence: "was this intentional?" opens a conversation; "this is wrong" closes one.

Drill: take any Review Kata from [04/04](../04-code-reading-gym/04-review-katas.md) and rewrite your harshest finding three ways — blocking, important, nit — choosing the *correct* severity, then soften the language without losing the point. Self-grade — Strong: the reader would thank you, fix it, and not feel talked down to.

Interview angle: code-review rounds ([08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md)) grade exactly this — finding the real issue, rating severity correctly, and communicating it kindly. Practice saying findings aloud.
