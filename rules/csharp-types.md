---
paths:
  - "**/*.cs"
---

# C#: Type System Discipline

Make the compiler reject impossible states, mixed-up primitives and unhandled variants. Define
errors and special cases out of existence instead of adding handlers for them.

## Semantic primitives

- Give an ID or value its own type where a mix-up is realistic, e.g. a method taking several IDs of
  the same primitive type. Don't wrap every ID by default.
- Use `readonly record struct OrderId(Guid Value)`: no allocation, no defensive copies. Never a
  non-`readonly` struct, and no `record class` for high-volume IDs.
- Validate once in a factory, trust the type downstream. `default(T)` bypasses the factory, so
  guard against it at the boundaries.
- Override `ToString()` to return the raw value.
- Wire the type at every boundary it crosses: `JsonConverter`, EF Core `ValueConverter`, Dapper
  `TypeHandler`, `IParsable<T>` for model binding. Prefer one small generic base over a new package.

## States and variants

- Nullable reference types are on; no `!` to silence a warning that points at a real gap.
- Closed variants: `abstract record` with `sealed` derived records (or language unions, where the
  project's C# version has them), consumed by `switch` expressions. The compiler cannot prove a record
  hierarchy exhaustive, so end with `_ => throw new UnreachableException()` and cover every variant
  in a test.
- No `bool` parameters or string/int constants for states; use an `enum` or a dedicated type.

## External data

- RPC payloads, JSON, config, environment variables, CLI args and database rows are untyped until
  parsed. Parse them at the boundary into the domain model; return `Result<T>` instead of throwing.
- Derive types from the authoritative schema (OpenAPI, EF model, migrations) instead of maintaining
  a parallel hand-written type.
