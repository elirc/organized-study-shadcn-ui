# 03 — Architecture and Patterns

The judgment module. Cartography told you *where*; this tells you *why*, *what else could have been*, and *what it costs*.

Order:
1. [01-boundaries-and-layers.md](01-boundaries-and-layers.md) — commands/registry/updaters/transformers layering; good boundaries and the leaks.
2. [02-data-model-and-persistence.md](02-data-model-and-persistence.md) — the registry item as the data model; the filesystem as the database; how to change the schema safely.
3. [03-validation-auth-and-permissions.md](03-validation-auth-and-permissions.md) — every validation layer mapped; the inverted trust model (client authenticates to servers, disk is the protected resource).
4. [04-side-effects-async-and-reliability.md](04-side-effects-async-and-reliability.md) — side-effect inventory, idempotency, retries, partial-failure story.
5. [05-pattern-catalog.md](05-pattern-catalog.md) — 16 pattern cards. The most interview-dense file in the curriculum.
6. [06-architecture-critique.md](06-architecture-critique.md) — strongest choices, real risks, and "what I'd change owning this for 3 months." Doubles as system-design prep with [08/04](../08-interview-prep/04-system-design-from-this-repo.md).

Vocabulary you'll exit with (all interview-grade, all defined in context): invariant, boundary, contract, ownership, idempotency, isolation, blast radius, consistency, migration, rollback.
