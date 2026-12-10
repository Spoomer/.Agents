---
paths:
  - "**/*Tests/**/*.cs"
  - "**/*Test/**/*.cs"
  - "**/*Tests.cs"
  - "**/*Test.cs"
  - "**/*.test.ts"
  - "**/*.test.tsx"
  - "**/*.spec.ts"
  - "**/*.spec.tsx"
---

# Testing: Test Behavior, Not Implementation

A test is a claim about what the code does for its users (a caller, an end user, another service).
Behavior is what they can observe: return values, errors, state they can read back, and effects on
outside systems (a request sent, a row written, a message emitted). Private helpers, internal call
order, intermediate data and which internal collaborator did the work are implementation.

Judge each test against two imagined edits:

- **Break the behavior** (wrong value, skipped effect, effect done twice). If the test still passes,
  it proves nothing. Usual causes: an assertion looser than the contract, an expected value computed
  by the code under test, a restated constant, an assertion on data the test built itself.
- **Change the internals** while keeping every observable result. If the test now fails, it is pinned
  to the implementation.

Keep tests that catch the first edit and survive the second; rewrite or delete the rest.

- Drive the code through its public interface with a concrete input.
- Derive the expected value from the requirement, never from a run of the code.
- Assert what the contract promises, no less and no more.
- A mock assertion is behavior only when the mocked system is external (payload sent to an API,
  "no charge on an empty cart"). Pair a "no call" assertion with a case where the call happens.
- Assert the error type or `Result` error callers branch on, not message wording no caller reads.
- An invariant (a key present in two tables, a compile-time check) is valid behavior to pin.
- A new test for a bug fix must fail without the fix: break once, watch it go red, restore.

Prefer no new test over a bad one. A test is bad when it mostly tests mocks, pins the implementation,
depends on timing or unrelated global state, or needs expensive infrastructure for a small fix. Then
use the closest executable check instead (a focused script, an HTTP request, a browser run).

When reporting a bug fix, name the test that failed before the fix together with its failure, and the
green run after. If no failing-before evidence was possible, say why and name the check used instead.
