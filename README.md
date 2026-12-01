# TresJS: pointer listeners are never removed

Minimal reproduction for `@tresjs/core` 5.12.0 (three 0.186).

```sh
pnpm install
pnpm dev
```

Press **Remount the primitive** and **Swap the mesh's handler** a few times each, then **Count listeners**.

- `src/Holder.vue` shows a shared object with `<primitive>` and its own `@click`. Each remount adds that mount's
  handler to the object and never removes the previous one: after 5 remounts the object has 6 `click` listeners,
  5 of them closures over unmounted components, and a click runs all of them.
- `src/App.vue` binds a mesh's `:onClick` to one of two handlers. After swapping, the mesh has both, and a click runs
  both.

Each count should stay at 1.
