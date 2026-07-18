# User Story Build Path

This suite gives you ten real feature stories to build inside this repository. Treat each story like a ticket from a tech lead: read the files, make a plan, implement the smallest correct change, test it, and then explain what changed with file evidence.

The difficulty progression starts with tiny UI edits in existing components, then moves into existing data, URL state, Next route handlers, registry schemas, CLI install behavior, and finally architecture-level caching/security decisions. The repo's main product paths are the `apps/v4` website documented in `CONTRIBUTING.md:35-41` and the `packages/shadcn` CLI registered in `packages/shadcn/src/index.ts:22-52`.

A story is done when:

- Every acceptance criterion can be verified by running or inspecting the app.
- Every touched file belongs to the feature path named in the story.
- TypeScript contracts still match the data being rendered or returned.
- Relevant tests are added or updated when behavior crosses a route, hook, schema, or CLI boundary.
- You can explain the change using exact file and line references.

How to use an AI assistant without getting the solution handed to you:

```text
I'm working on Story X. I'm stuck on Y. Here is what I've tried: Z.
Don't give me the solution. Ask me questions that help me figure it out.
Point me to the relevant files and line ranges, but make me explain the next step before you show code.
```

Use that prompt when you feel blocked. The goal is not to avoid help; the goal is to keep your hands on the steering wheel.

