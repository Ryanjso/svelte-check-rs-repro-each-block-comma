# Repro: `{#each}` block iterator type error in svelte-check-rs

## Bug

`svelte-check-rs` sometimes produces the following error on `{#each}` blocks:

```
Error: Type '{ length: number; }' must have a '[Symbol.iterator]()' method that returns an iterator
```

The root cause is that the svelte-check-rs transformer generates a `{ length: number }` type
for the expression passed to `{#each}`, instead of preserving the actual array or iterable type.
TypeScript then rejects this because `{ length: number }` is not iterable.

## Patterns included

This repro includes several patterns that exercise `{#each}` in ways that may trigger the bug:

- **`src/lib/List.svelte`** — Direct array prop iteration, `$derived` filtered array, and
  `Object.entries()` iteration. The `$derived` filter and `Object.entries` patterns are
  particularly interesting because the transformer must propagate the return type through
  a chain of expressions.

- **`src/lib/NestedList.svelte`** — Nested `{#each}` blocks where the inner loop iterates
  over a property of the outer loop variable (`group.items`). The transformer must resolve
  the member access to get the iterable type.

- **`src/lib/DerivedList.svelte`** — `$derived` with `Array.from()` producing the iterable.
  This is the pattern most likely to trigger the `{ length: number }` error because
  `Array.from` accepts `ArrayLike<T>` (which has `{ length: number }`), and the transformer
  may use the input type instead of the output type.

## Reproducing

```bash
pnpm install
pnpm check
```

If the simple patterns here do not trigger the error, the bug may require more specific
conditions such as:

- Complex generic type parameters flowing through `$derived`
- Intersection types or conditional types producing the iterable
- Re-exported types from other modules
- Longer chains of derived transformations

In our real codebase, the error appears on arrays that come from data transformation
pipelines (e.g., `.map().filter().sort()` chains on API response data).

## Debugging with `--emit-ts`

To see the TypeScript that svelte-check-rs generates for each `.svelte` file:

```bash
npx svelte-check-rs --emit-ts
```

Look at the generated output for any file that triggers the error. The `{#each}` block
will have been transformed into something like:

```ts
for (const item of expression as { length: number }) { ... }
```

instead of the correct:

```ts
for (const item of expression as Item[]) { ... }
```

This confirms the transformer is losing the array type information and falling back to
`{ length: number }`.
