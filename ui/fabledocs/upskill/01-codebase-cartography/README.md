# 01 — Codebase Cartography

Before you can change a codebase safely you need a map: what exists, who owns what, where the public surface is, and which flows carry the value. This module builds that map for shadcn/ui and teaches the transferable skill of *building one for any repo in your first week*.

Order:
1. [01-system-map.md](01-system-map.md) — the shape: workspaces, ownership, public vs private.
2. [02-file-reading-order.md](02-file-reading-order.md) — 28 files in reading order with junior/mid/senior tracks.
3. [03-domain-glossary.md](03-domain-glossary.md) — registry, item, style, base, block… the nouns, with code locations.
4. [04-runtime-and-tooling-map.md](04-runtime-and-tooling-map.md) — pnpm/turbo/tsup/next/vitest/bun and which process runs where.
5. [05-key-flows.md](05-key-flows.md) — eight end-to-end traces. The core artifact of the whole curriculum.

Interview relevance: "walk me through how you'd approach an unfamiliar codebase" is a standard mid-level behavioral/technical hybrid. Your answer after this module: *manifests → entry points → one full flow → tests → then breadth*, with this repo as your worked example.
