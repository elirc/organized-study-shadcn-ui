# Maintainer Communication

The meta-skill: get help and ship contributions **without outsourcing your thinking**. A maintainer's time is the scarcest resource in open source; respect it by doing the work of making your question or proposal cheap to answer.

## Asking for help (the "I tried X" ladder)

Bad: "How does the resolver work?" (outsources reading you could do.)
Good: "I traced `resolveRegistryTree` to the topo sort at [resolver.ts:622](../../../packages/shadcn/src/registry/resolver.ts#L622); I understand deps-before-dependents, but I can't see why themes get a *second* sort at [294-302](../../../packages/shadcn/src/registry/resolver.ts#L294-L302) after the topo sort already ran. Is it because topo order doesn't guarantee theme-first? — here's the case I think shows it: [minimal example]."

The ladder before you ask: (1) read the code + its test, (2) reproduce with a minimal example, (3) form a specific hypothesis, (4) ask the *narrow* question with your hypothesis attached. Attaching a hypothesis lets the maintainer correct a sentence instead of writing an essay.

## Bug reports (minimal reproduction is the gift)

Template:
```markdown
### What happened
`shadcn add @acme/x` returns 401 though the token is valid in curl.

### Repro (minimal)
1. components.json registries: {"@acme": {url, headers: {Authorization: "Bearer ${ACME_TOKEN}"}}}
2. ACME_TOKEN set in shell profile (not .env)
3. run add → 401

### Expected vs actual
Expected: fetch succeeds / or a message naming the missing var.
Actual: bare RegistryUnauthorizedError.

### My diagnosis (optional but valued)
I think .env loading at add.ts:71 reads project cwd, and my token is in the
shell profile not .env.local, so builder.ts drops the header. Confirming?

### Env
shadcn 4.7.0, node 22, pnpm 9, macOS.
```
A report with a diagnosis attached often *is* the fix conversation.

## Proposing a feature

Lead with the problem and the user, not the solution. "Registry authors only find dangling `registryDependencies` when consumers fail to install (referential integrity is checked at read — [03/02](../03-architecture-and-patterns/02-data-model-and-persistence.md)); could a `lint-registry` command shift that left?" invites discussion. "Please add `lint-registry`" invites a no. For anything touching a public contract, offer to write an RFC ([07/02](02-writing-prs-and-rfcs.md)) — that signals you understand the blast radius.

## Responding to review

- Disagreement, respectfully: "I see the concern about coupling. My reasoning was that these two `TARGET_ALIAS_KEYS` are the *same* invariant, so drift is a real bug — but if you'd rather keep them separate to avoid coupling the modules, I'll revert and add a comment cross-referencing them instead. Your call." (States your reasoning, yields the decision to the owner.)
- Getting a hard "no": thank them, ask what *would* be acceptable, move on. The relationship outlasts the PR.
- Nits: just apply them; arguing a nit costs more than the nit.

## The three things that build maintainer trust fastest

1. **Small, tested, well-described PRs** that follow existing patterns — start with a junior ticket, not a refactor.
2. **Reproductions and diagnoses** attached to every report — you're doing their triage for them.
3. **Reading the room** — respecting `.strict()` configs, honest TODOs, and generated-file boundaries shows you read before you wrote.

## What "not outsourcing your thinking" means in practice

Using this curriculum, an LLM, or a colleague to *accelerate* understanding is fine; using them to *replace* it is what maintainers smell instantly (a PR that doesn't understand its own change, a question answerable by reading the linked file). The tell is whether you can defend the change under one follow-up question. If you can't, you're not ready to send it.

Drill: write the bug report for a real behavior you found while doing the [debugging scenarios](../05-quality-engineering/03-systematic-debugging.md) — minimal repro, expected/actual, your diagnosis with anchors. Self-grade — Strong: a maintainer could confirm or correct it in one reply because you did all the narrowing.

Interview angle: "tell me about a disagreement" / "how do you ask for help" / "describe working with someone senior" — the ladder, the respectful-disagreement script, and the trust-building list are your STAR material ([08/06](../08-interview-prep/06-behavioral-star-stories.md)).
