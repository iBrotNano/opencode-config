---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
---

# Test-Driven Development

TDD is the red -> green loop. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

When exploring the codebase, read `docs/architecture/12-glossary.md` (if it exists) so test names and interface vocabulary match the project's domain language. Also, respect the architecture documented in `docs/architecture/*`.

Create tests at `tests/unit` for unit tests and `tests/integration` for integration tests. The directory structure inside those folders should mirror the source code structure. Every test class is named after the class it tests.

```plain
src
└── feature
    └── file.py

tests
├── unit
│   └── feature
│       └── test_file.py
└── integration
    └── feature
        └── test_file.py
```

If there are any manual tests to be done, document them clearly with steps to reproduce, expected outcomes, and any prerequisites in tabular form at `tests/manual/<feature-name>.md`. Give every Test an identifier composed of a prefix `TC`, followed by the <issue-id> and a sequential number, e.g., `TC-<issue-id>-1`, `TC-<issue-id>-2`, etc.

## Test portfolio

A **seam** is a public boundary where behavior can be observed without reaching into internals. Choose the test level based on the behavior and risk, not the number of classes or methods.

Use this default balance:

- **Many unit tests** for business rules, calculations, domain models, algorithms, and edge cases. Keep them focused, deterministic, and fast; exercise the behavior through the smallest useful public interface.
- **Few integration/seam tests** for APIs, databases, messaging, and external systems. Use them to verify important contracts and that components work across those boundaries; avoid repeating cases already covered thoroughly by unit tests.
- **As few tests as practical** for internal collaboration, helper classes, and trivial wiring. Add a test only when that code has meaningful behavior or a risk that is not covered at a more valuable level.

For work with several components or unclear boundaries, identify the few important seams and agree their scope with the user before adding integration tests. Routine unit tests for clear domain behavior do not need this extra approval.

## Seams: where integration tests go

A seam is the public boundary used to verify behavior across components. Typical integration seams include API endpoints, database access, message handlers, and adapters to external systems. State what each proposed seam catches and what it does not; test the contract and observable result rather than internal calls.

When the shape of an interface is itself in question (how deep the module is, where the seam belongs, what the interface should expose), consult the Skill @codebase-design for the vocabulary. It is the shared source of the module, interface, depth, seam, adapter, leverage and locality terms.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

For each behavior, don't go the happy path only. Cover relevant edge cases at the most useful level, usually with unit tests for domain logic and boundary tests for integration-specific behavior:

- the normal case;
- documented boundaries and limit values;
- expected error cases;
- empty or missing data;
- security or data-loss scenarios;
- concurrency or repeated execution, when relevant;
- invariants that should hold across a broad range of inputs.

Prefer focused examples, parameterized tables, or property-based tests over duplicating the same behavior across many nearly identical test methods.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage, not the red → green implementation cycle.
