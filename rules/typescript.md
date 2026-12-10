---
paths:
  - "**/*.ts"
  - "**/*.tsx"
---

# TypeScript: Type System Discipline

Make the compiler reject impossible states, mixed-up primitives and unhandled variants. The C#
counterpart is `csharp-types.md`; the principles are the same.

## States and variants

- Model variants as discriminated unions with a literal discriminant (`kind`). No bags of optional
  fields whose valid combinations live in someone's head.
- End every `switch` over a union or enum with an exhaustiveness check, so a new variant fails the
  build until it is handled:
  ```ts
  default: {
    const unhandled: never = value;
    throw new Error(`Unhandled variant: ${JSON.stringify(unhandled)}`);
  }
  ```
  Where the project has typescript-eslint, `@typescript-eslint/switch-exhaustiveness-check` is the
  lever that enforces it.
- Build the shape so the illegal value cannot be constructed (`[T, ...T[]]` for non-empty, `start`
  plus `duration` for a range). Strengthen a type only where the loose one forces `!`, a cast or a
  "should never happen" throw.
- No `boolean` parameters or string constants for states; use a union of literals.

## Casts and narrowing

- External data is `unknown`, never `any`.
- No `as` except directly after validation. Use `satisfies` to check a value without widening it.
- Narrow in this order of preference: discriminant `switch`, `in`, `typeof`/`instanceof`, type guard.
- A type guard (`isX`, `hasX`) must actually verify its claim. A lying guard is worse than `as`.
- Brand a primitive (`string & { readonly __brand: "OrderId" }`) only where a mix-up is realistic.
  The brand comes from a verifying guard or parser, never from `as`.
- No non-null assertion `!` to silence a check that points at a real gap.

## Boundaries

- Parse data where it enters (HTTP responses, `localStorage`, URL and search params, env, `postMessage`)
  into a named domain type. Use the repository's schema library (e.g. zod) and infer the type from the
  schema instead of writing a type and a guard by hand. Inside, trust the types.
- Derive types from their source (`Pick`, `Omit`, `ReturnType`, `Awaited`, `typeof`, `z.infer`,
  generated API types) before declaring a parallel interface.

## Modules

- Imports at the top of the module, types via `import type`. No inline `import()` in function bodies
  or type positions. Exception: deliberate code splitting (`React.lazy`, `next/dynamic`).
- No `console.log` in shipped code; use the project's logger.
