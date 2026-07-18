# Type System and Contracts

TypeScript's job in this repo is not autocomplete — it's carrying **contracts** between three parties who never meet: registry authors, the CLI, and the site. This file walks the type techniques in ascending sophistication, each anchored.

## 1. Inference and single-source types

`z.infer<typeof schema>` everywhere ([schema.ts:193](../../../packages/shadcn/src/registry/schema.ts#L193), [add.ts:319](../../../packages/shadcn/src/commands/add.ts#L318-L320)) — the validator is the type. Change the schema, every consumer's types shift, the compiler finds the fallout. That's *leverage*: one edit, machine-checked propagation.

## 2. Literal types and `as const`

[`BASE_COLORS ... as const`](../../../packages/shadcn/src/registry/constants.ts#L11-L40) — freezes names to literal types. [`TARGET_ALIAS_KEYS = [...] as const`](../../../packages/shadcn/src/utils/add-components.ts#L258-L259) then `type TargetAliasKey = (typeof TARGET_ALIAS_KEYS)[number]` — the array *is* the type; a custom type guard (`isTargetAliasKey`, [266-268](../../../packages/shadcn/src/utils/add-components.ts#L266-L268)) bridges runtime strings back into the union. This trio (const array → indexed type → guard) is the idiomatic TS answer to "enum-like values that must exist at runtime."

## 3. Narrowing

- Tag-based: `file.type === "registry:page"` narrows the discriminated union ([schema.ts:100-114](../../../packages/shadcn/src/registry/schema.ts#L100-L114)) so `file.target` is `string`, not `string | undefined`.
- `Extract` for variant helper types: [`RegistryFontItem = Extract<RegistryItem, { type: "registry:font" }>`](../../../packages/shadcn/src/registry/schema.ts#L199).
- Non-null assertions where an invariant guarantees presence: `filesByTarget.get(targetKey)!` ([add-components.ts:293](../../../packages/shadcn/src/utils/add-components.ts#L293)) — legitimate *only* because the two lines above establish the key. Every `!` is a claim; in review, ask "where's the establishing line?"

## 4. Generics with constrained defaults

[`searchItems<T extends {...} = SearchableItem>`](../../../packages/shadcn/src/registry/search.ts#L76-L105) — generic over item shape, constrained to searchable fields, defaulted for the common case; options type *borrows* from a library's signature via `Pick<Parameters<typeof fuzzysort.go>[2], "keys" | "threshold" | "limit">` ([L88](../../../packages/shadcn/src/registry/search.ts#L88)). That `Parameters<...>[2]` trick — deriving your types from a dependency's so they can't drift — is a mid-level-signal move worth practicing.

## 5. `unknown`, `any`, and containment

Policy visible in code: network data is parsed, never asserted ([resolver.ts:82-84](../../../packages/shadcn/src/registry/resolver.ts#L82-L84)). The few `any`s are **contained** — the fetch cache `Map<string, Promise<any>>` ([fetcher.ts:24](../../../packages/shadcn/src/registry/fetcher.ts#L24)) is safe because every exit path re-parses; the site's LRU declares the eslint-disable *visibly* ([lib/registry.ts:15-16](../../../apps/v4/lib/registry.ts#L15-L16)). Review rule: an `any` is a hole in the wall — acceptable if every door out of the room has a checkpoint.

## 6. Strictness as compatibility policy

[`rawConfigSchema ... .strict()`](../../../packages/shadcn/src/registry/schema.ts#L28-L62) rejects unknown keys in `components.json` (typo protection for humans) while [`registryItemWithSourceSchema ... .passthrough()`](../../../packages/shadcn/src/registry/resolver.ts#L112-L120) preserves unknown fields on items (forward compatibility for machines). Same library, opposite settings, both *deliberate*. When an interviewer asks about API versioning, this contrast — strict for human-authored config, tolerant for machine-to-machine payloads — is a complete answer in two sentences.

## 7. Coercion and defaults at the boundary

`z.coerce.boolean().default(false)` ([schema.ts:32, 42](../../../packages/shadcn/src/registry/schema.ts#L32)) — JSON from the wild may have strings where booleans belong; coerce once at the edge so the interior never checks. "Parse, don't validate" in its practical form.

## Sharp edges to be able to name

- Schema/JSON-Schema duplication ([schema.ts:3-4](../../../packages/shadcn/src/registry/schema.ts#L3-L4)) — types can't check across a copy-paste boundary.
- `workspaceConfigSchema = z.record(configSchema)` with a TODO admitting the key is untyped ([schema.ts:77-79](../../../packages/shadcn/src/registry/schema.ts#L77-L79)) — breadth of keys traded against a breaking change; read the comment, it *says so*.
- `deepPartial()` on registry-base config ([init.ts:86](../../../packages/shadcn/src/commands/init.ts#L86), [schema.ts:182](../../../packages/shadcn/src/registry/schema.ts#L182)) — deep-partial types are honest about incompleteness but push undefined-handling everywhere downstream.

## Drills

1. Delete (mentally) the `.strict()` from `rawConfigSchema`. Which user error now passes silently, and where does it finally surface?
2. Write the type-level chain for `TARGET_ALIAS_KEYS` from scratch: const array → union type → guard → usage in a `Map` key. Compare with [add-components.ts:258-294](../../../packages/shadcn/src/utils/add-components.ts#L258-L294).
3. Find one more `!` assertion in resolver.ts and write the sentence that justifies it (or fails to).

## Interview angle

- "zod vs interfaces" → [08/01 Q3](../08-interview-prep/01-js-ts-node-deep-dive.md#q3).
- "Discriminated unions" → Q4, with the `target`-requiredness example.
- "unknown vs any" → Q13, with containment as the criterion.
- "How do you version a JSON contract?" → strict-vs-passthrough contrast + the Accept header ([fetcher.ts:54](../../../packages/shadcn/src/registry/fetcher.ts#L54)) → [08/03 Q7](../08-interview-prep/03-api-and-data-modeling-questions.md).
