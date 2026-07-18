# Mission Learning Path

This suite is a training campaign for this repo. It is not organized like reference documentation; it is organized like reps in the gym. Each mission asks you to open real files, trace real code, answer questions, and self-grade using file evidence.

The repository has two main practice arenas: the `apps/v4` Next.js/Fumadocs website described in `CONTRIBUTING.md:35-41`, and the `packages/shadcn` CLI package registered from `packages/shadcn/src/index.ts:22-52`. The missions move from orientation, components, routes, and props into URL state, registry contracts, dependency resolution, security, performance, and testing.

Recommended pacing:

1. Do one Junior mission per sitting until you can cite files without looking at the answer.
2. Do Mid-Level missions in pairs because each one builds a trace across more than one file.
3. Do Senior missions slowly and write your own review notes before reading the self-grade section.

Self-grade rule: a strong answer names a file, line range, and reason. "The search query lives in Nuqs" is weak. "The search query is stored with `useQueryState('q')` in `apps/v4/hooks/use-search-registry.ts:31-36`, and changing it resets page in `apps/v4/hooks/use-search-registry.ts:61-64`" is strong.

This suite differs from normal documentation because each mission asks you to act: trace, annotate, test mentally, review a hypothetical diff, or explain a system behavior under pressure.

