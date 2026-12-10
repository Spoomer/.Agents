# Comments and Doc Comments

This file is the single source for comment rules. Skills and agents refer to it instead of restating it.

## Precedence

A project's own comment rules (its `CLAUDE.md`, `AGENTS.md` or `.claude/rules/*`) take precedence over this
file wherever they differ. Never delete a comment or doc comment the project explicitly requires.

## Default: no comments

Code explains itself through names, small methods, types and structure. Write no comment unless it
falls under one of these exceptions:

- License or legal headers.
- Non-obvious behavior forced by something we cannot change: an external dependency, platform,
  vendor, protocol or legacy data format. State the constraint in one or two sentences.
- Doc comments that define a public API contract (see below).
- A link to an RFC or public specification that explains a constraint the code cannot express.
- Formatter or analyzer directives whose rule is faulty, pedantic or style-only for this spot.

A surprise in our own code is not an exception. Remove the need for the comment instead: rename,
extract a method, introduce a type, or reshape the code.

## Doc comments

- Only on the public API surface: SDKs, published packages, public interfaces consumed by other teams
  or projects. Not on internal or private members.
- A short `<summary>` (JSDoc: one sentence). `<param>`, `<returns>` and `<exception>` only where the
  name and type don't already say it; never an empty tag.
- Never `<remarks>`.

## Always forbidden

- Commented-out code. Git is the history.
- Narration that restates the next line, banners and section dividers.
- History and process: how the code came about, which alternatives were weighed, who asked for it.
- References to issues or tickets, including links, and references to working documents such as
  doc paths, decision markers, and line numbers in other files.
- `TODO`/`FIXME` without an agreed ticket; track open work on the board instead.
- Long justifications for a workaround. A workaround that needs a paragraph is the bug; fix the code.
- Any language other than English.

## Suppressions

Analyzer and compiler suppressions (`#pragma warning disable`, `[SuppressMessage]`, the
null-forgiving `!`, `eslint-disable`, `@ts-ignore`, `@ts-expect-error`) are allowed only when the
rule is faulty, pedantic or style-only for this spot. If the rule protects correctness or safety,
fix the code instead.
