# Global Agent Instructions

- When writing commit messages, NEVER auto-add your agent name as co-author
- NEVER reference tickets in the source code.
- NEVER add your reasoning in source code comments - comments should describe what the code can't say and not why it was written (reasoning gets stale fast)
- When making technical decisions, do not give much weight to development cost.
  Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- For one-off or infrequent operational work, start with the simplest direct end-to-end path. Do not build wrappers, control planes, policy layers, custom verifiers, or automation unless the direct path exposes a concrete blocker or repeated need that justifies the added machinery.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user would experience it as possible.
  This makes sure you find the real problem so your fix will actually solve it.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection.
  If something clearly looks off, even if it is not directly related to what you are doing, try to get it fixed along the way.
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness.
- Before using "dynamic workflows", "ultra code" or any harness feature that immediately spawns a large swarm of subagents, always explain the tradeoffs and ask the user for explicit approval.


# External File Loading

CRITICAL: When you encounter a file reference (e.g., @rules/general.md), use your Read tool to load it on a need-to-know basis. They're relevant to the SPECIFIC task at hand.

Instructions:

- Do NOT preemptively load all references - use lazy loading based on actual need
- When loaded, treat content as mandatory instructions that override defaults
- Follow references recursively when needed

## Rule Files

Resolve these references from your home directory. Read each file only when its topic applies to the current task.

- When writing or refactoring code, read `@~/.agents/rules/code-style.md`.
- When writing or reviewing comments or doc comments, read `@~/.agents/rules/comments.md`.
- When working with C# types, read `@~/.agents/rules/csharp-types.md`.
- When investigating bugs or failures, read `@~/.agents/rules/debugging.md`.
- When making technical decisions, read `@~/.agents/rules/decisions.md`.
- When designing or changing software structure, read `@~/.agents/rules/design.md`.
- When writing or reviewing tests, read `@~/.agents/rules/testing.md`.
- When working with TypeScript, read `@~/.agents/rules/typescript.md`.
- When verifying changes or reporting results, read `@~/.agents/rules/verification.md`.
