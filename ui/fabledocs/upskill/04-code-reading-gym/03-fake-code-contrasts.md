# Fake-Code Contrasts

Nine bad-vs-better pairs. **Every snippet here is fake** (labeled), written to expose a novice instinct; each pair ends by pointing at the real code in this repo that embodies the better shape. Read the bad one first and articulate *why* it's bad before reading on.

---

## Contrast 1: Trusting remote JSON

```ts
// Illustrative fake code: not from this repo
const item = await fetch(url).then(r => r.json())
await fs.writeFile(item.files[0].target, item.files[0].content)
```

Failure: `item` is `any`; a malformed or hostile payload crashes later or writes anywhere on disk.

```ts
// Illustrative fake code: not from this repo
const raw = await fetch(url).then(r => r.json())
const item = registryItemSchema.parse(raw)          // shape enforced at the boundary
for (const f of item.files ?? []) {
  if (!isSafeTarget(f.target ?? "", cwd)) throw new UnsafeTargetError(f.target)
}
```

Real shape: parse at [resolver.ts:80-104](../../../packages/shadcn/src/registry/resolver.ts#L80-L104); target gate at [add-components.ts:447-462](../../../packages/shadcn/src/utils/add-components.ts#L447-L462).

## Contrast 2: Caching values, racing requests

```ts
// Illustrative fake code: not from this repo
const cache = new Map<string, Item>()
async function get(url: string) {
  if (cache.has(url)) return cache.get(url)!
  const item = await fetchItem(url)   // two concurrent callers BOTH pass the has() check
  cache.set(url, item)
  return item
}
```

Failure: concurrent callers duplicate the fetch — the check-then-act spans an `await`.

```ts
// Illustrative fake code: not from this repo
const cache = new Map<string, Promise<Item>>()
function get(url: string) {
  if (!cache.has(url)) cache.set(url, fetchItem(url).catch(e => { cache.delete(url); throw e }))
  return cache.get(url)!
}
```

Real shape: [fetcher.ts:45-51](../../../packages/shadcn/src/registry/fetcher.ts#L45-L51) — which notably *lacks* the `.catch` eviction; that's Ticket 3. The contrast teaches both the pattern and the wart.

## Contrast 3: Clobbering user config

```ts
// Illustrative fake code: not from this repo
await fs.writeFile(".env.local", Object.entries(envVars).map(([k,v]) => `${k}=${v}`).join("\n"))
```

Failure: destroys the user's existing secrets. The single most trust-destroying bug a scaffolding tool can ship.

```ts
// Illustrative fake code: not from this repo
const existing = await readIfExists(envPath)
const newKeys = keysIn(envVars).filter(k => !hasKey(existing, k))
if (newKeys.length === 0) return { added: [] }        // idempotent no-op
await fs.writeFile(envPath, mergeAppendOnly(existing, pick(envVars, newKeys)))
```

Real shape: [update-env-vars.ts:61-97](../../../packages/shadcn/src/utils/updaters/update-env-vars.ts#L61-L97).

## Contrast 4: Editing code with string surgery

```ts
// Illustrative fake code: not from this repo
source = source.replace(/from "@\/registry\/new-york-v4\//g, 'from "@/components/')
```

Failure: silently corrupts template literals, comments, or near-miss paths; every new alias adds a regex; nobody can enumerate the behavior.

```ts
// Illustrative fake code: not from this repo
for (const decl of sourceFile.getImportDeclarations()) {
  const spec = decl.getModuleSpecifierValue()
  const mapped = aliasMap.resolve(spec)
  if (mapped) decl.setModuleSpecifier(mapped)
}
```

Real shape: [transformers/index.ts](../../../packages/shadcn/src/utils/transformers/index.ts) pipeline over ts-morph. And the honest counterpoint — the site's regex `fixImport` ([lib/registry.ts:252-286](../../../apps/v4/lib/registry.ts#L252-L286)) — is acceptable *because* blast radius is display-only. Recite both halves.

## Contrast 5: One giant error type

```ts
// Illustrative fake code: not from this repo
if (!res.ok) throw new Error("fetch failed: " + res.status)
```

Failure: callers can't branch (retry 5xx? reauth 401?); users get transport jargon.

```ts
// Illustrative fake code: not from this repo
if (res.status === 401) throw new RegistryUnauthorizedError(url, serverDetail)
if (res.status === 404) throw new RegistryNotFoundError(url, serverDetail)
throw new RegistryFetchError(url, res.status, serverDetail)
```

Real shape: [fetcher.ts:95-115](../../../packages/shadcn/src/registry/fetcher.ts#L95-L115) + RFC 7807 detail extraction (L70-92).

## Contrast 6: Prompt without an escape hatch

```ts
// Illustrative fake code: not from this repo
const { confirm } = await prompts({ type: "confirm", message: "Overwrite CSS variables?" })
if (!confirm) process.exit(1)
```

Failure: hangs every CI pipeline that runs the command.

```ts
// Illustrative fake code: not from this repo
if (!options.yes && !isDryRun) {
  const { confirm } = await prompts({ ... })
  if (!confirm) exitCleanly()
}
```

Real shape: [add.ts:112-134](../../../packages/shadcn/src/commands/add.ts#L112-L134); tests rely on the guards ([helpers.ts:44-46](../../../packages/tests/src/utils/helpers.ts#L44-L46)).

## Contrast 7: Coupling UI to fetch-shape (site-flavored)

```tsx
// Illustrative fake code: not from this repo
"use client"
export function Preview({ name }: { name: string }) {
  const [code, setCode] = useState("")
  useEffect(() => { fetch(`/api/source?name=${name}`).then(r => r.text()).then(setCode) }, [name])
  return <><LivePreview name={name} /><Highlighter code={code} /></>   // highlighter ships to client
}
```

Failure: waterfall fetch after hydration, highlighter library in the bundle, loading states for build-time-known data.

```tsx
// Illustrative fake code: not from this repo
export async function Preview({ name }: { name: string }) {   // server component
  const source = await readAndHighlight(name)                  // build-time work
  return <PreviewTabs component={<Demo/>} source={source} />   // client child gets rendered nodes
}
```

Real shape: [component-preview.tsx:83-110](../../../apps/v4/components/component-preview.tsx#L83-L110) / [component-preview-tabs.tsx:1,48](../../../apps/v4/components/component-preview-tabs.tsx#L48).

## Contrast 8: Order-blind install

```ts
// Illustrative fake code: not from this repo
await Promise.all(items.map(installItem))   // fast! and wrong
```

Failure: dependent installs before its dependency; theme variables arrive after components consumed them; file watcher rebuilds N times mid-state.

```ts
// Illustrative fake code: not from this repo
const ordered = topologicalSort(items, edgesFrom(items))
for (const item of ordered) await installItem(item)   // serial, ordered, boring — correct
```

Real shape: [resolver.ts:289-302](../../../packages/shadcn/src/registry/resolver.ts#L289-L302) + serial updaters ([add-components.ts:116-155](../../../packages/shadcn/src/utils/add-components.ts#L116-L155)). "Boring and ordered beats fast and interleaved" — for side effects.

## Contrast 9: Silent catch

```ts
// Illustrative fake code: not from this repo
try { const dep = await fetchItem(name) } catch {} // keep going, whatever
```

Failure: data quietly missing; the eventual symptom is far from the cause.

```ts
// Illustrative fake code: not from this repo
try { const dep = await fetchItem(name) }
catch (e) {
  if (e instanceof RegistryNotConfiguredError) throw e        // actionable → surface
  logger.debug(`skipping optional dep ${name}: ${e}`)          // tolerated → visible
}
```

Real shape — and the honest wart: [resolver.ts:444-467](../../../packages/shadcn/src/registry/resolver.ts#L444-L467) *does* discriminate the error type in `namespaces.ts` ([46-58](../../../packages/shadcn/src/registry/namespaces.ts#L46-L58)) but the resolver's inner catch is a bare swallow with only a comment. The better shape is what P3 in the [critique](../03-architecture-and-patterns/06-architecture-critique.md) proposes.

---

Drill: for contrasts 2, 3, and 8, write the *test* that fails on the bad version and passes on the good one (that's the skill reviews actually need). Self-grade — Strong: each test targets the observable behavior (duplicate fetch count, preserved env value, install order), not the implementation.
