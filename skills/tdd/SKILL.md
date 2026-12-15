---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Seams: where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

**Test only at pre-agreed seams.** Before writing any test, write down the seams under test and confirm them with the user. No test is written at an unconfirmed seam. You can't test everything, so agreeing the seams up front is how testing effort lands on the critical paths and complex logic instead of every edge case.

Ask: "What's the public interface, and which seams should we test?" Give each proposed seam a one-line note on what it catches and what it misses.

When the shape of that interface is itself in question (how deep the module is, where the seam belongs, what the interface should expose), call the Skill tool with "codebase-design" for the vocabulary. It is the shared source of the module, interface, depth, seam, adapter, leverage and locality terms, and it is a reference to consult, not a session to run.

## Proof obligation

Before each new test, name:

- **Contract:** the observable behavior or invariant protected.
- **Regression:** a plausible production defect that would make it fail.
- **Gap:** why existing tests would miss that defect.

Extend an existing case or table when it owns the same contract. Another layer earns a test only for a distinct boundary risk, such as serialization, persistence, or lifecycle.

Test at the agreed seam using production paths. If proof requires a test-only export, getter, flag, or wrapper, reconsider the seam first.

### Property-based tests (optional)

Choose generated inputs only when an observable invariant at the agreed seam can catch a plausible regression that a small table of examples would miss. Round trips, idempotency, and ordering invariants are good candidates. Name the invariant independently of the implementation. A passing run covers the inputs exercised, not every possible input.

Keep the default run fast and replayable: bound the case count and input size, prefer a fast in-process seam over repeated database or network calls, and save a minimized failing input or the seed needed to replay it. Keep discovered regressions in the default run.

Run longer exploration separately with a time budget. For native Go fuzz tests, keep the seed and regression corpus small enough for routine `go test -race` runs. Use `-fuzz` with `-fuzztime` for a separate exploration run, and add `-race` to that run when investigating races.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Manufactured proof:** the mock or fixture supplies the behavior the assertion claims production provides. Fixtures supply inputs and boundary responses; production must produce the asserted outcome.
- **Mock drift:** a boundary mock returns, raises, or writes something the real dependency would not. Ground its behavior in an independent source: a recorded response, dependency documentation or types, or a contract test.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first and observe it fail because the named behavior is missing or broken, rather than an unrelated setup, import, or type error. Then write only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `code-review` skill), not the red → green implementation cycle.
