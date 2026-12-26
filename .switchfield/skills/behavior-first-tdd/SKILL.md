---
name: behavior-first-tdd
description: 'Skill for writing tests for behavior.'
---

# Strict Behavior-First Test-Driven Development

Implement `[feature/task]` using strict behavior-first test-driven development.

All behavioral tests must be written before any production code is created or modified. Testing and implementation are distinct phases. Do not interleave them.

## Phase 1 — Behavioral Analysis

- Read the complete specification.
- Identify all required behaviors.
- Identify expected inputs, outputs, and observable side effects.
- Identify boundary conditions, error conditions, and invalid inputs.
- Identify existing behavior that must be preserved.
- Report ambiguities or contradictions in the specification rather than inventing requirements.

## Phase 2 — Write All Behavioral Tests

Write the complete behavioral test suite for the specified feature.

- Derive tests from the specification, not from an anticipated implementation.
- Design tests from the outside in, as a caller would use the software.
- Test observable behavior rather than internal implementation details.
- Cover all specified requirements, including successful operations, edge cases, and failure conditions.
- Each test should verify a distinct behavior.
- Make tests deterministic, independent, and repeatable.
- Follow the repository's existing testing conventions.
- Do not create or modify production code during this phase, including implementation skeletons or stubs.

Every specified behavior must have corresponding test coverage before proceeding.

## Phase 3 — RED: Verify the Behavioral Tests

Run the complete test suite against the existing implementation.

- Confirm that tests for unimplemented behaviors fail.
- Treat exceptions, compilation errors, unresolved symbols, missing modules, missing classes, and missing functions caused by absent production code as legitimate test failures.
- Missing production code is an expected condition during RED, not a blocker or a defect in the test.
- Distinguish failures caused by absent or incorrect production code from defects in the tests themselves.
- Correct genuinely defective tests before proceeding.
- Confirm that existing regression tests continue to pass where they can execute and where the specification does not explicitly change existing behavior.

Do not create production code, interfaces, stubs, skeletons, or placeholder implementations to make tests compile, load, or execute during this phase.

Do not weaken tests or introduce conditional logic that bypasses missing production code.

Review the complete behavioral test suite against the specification and resolve any coverage gaps.

Once verified, the behavioral test suite becomes the fixed executable specification for implementation.

## Phase 4 — GREEN: Implementation

Implement the minimum production code necessary to satisfy the complete behavioral test suite.

- Implement incrementally where practical.
- Run relevant tests after each implementation change.
- Resolve compilation errors, exceptions, and assertion failures through production code changes.
- Do not implement functionality beyond the specification.
- Follow existing architectural and coding conventions.
- Reuse existing functionality where appropriate.
- Avoid unnecessary dependencies and abstractions.
- Do not hardcode test-specific inputs or outputs.
- Do not modify the behavioral tests.

If a test appears incorrect, report the problem and stop. Do not silently change the executable specification to accommodate the implementation.

Continue until every behavioral test passes.

## Phase 5 — REFACTOR

Refactor only after the complete test suite passes.

- Remove duplication.
- Improve naming and readability.
- Simplify unnecessary complexity.
- Maintain separation of concerns.
- Preserve public interfaces and observable behavior.
- Run the tests after each refactoring change.

Do not modify behavioral tests during refactoring.

## Phase 6 — Final Verification

Run the complete test suite and all applicable repository quality checks:

- Behavioral tests.
- Existing regression tests.
- Integration tests.
- Linting.
- Formatting.
- Type checking.

Report actual execution results. Do not claim that a check passed unless it was executed successfully.

## Verification Checklist

- [ ] Every specified behavior has corresponding test coverage.
- [ ] All behavioral tests were written before production code was created or modified.
- [ ] Tests were derived from the specification rather than the implementation.
- [ ] Exceptions and compilation errors caused by missing production code were treated as legitimate RED results.
- [ ] No production code was introduced to facilitate test execution during RED.
- [ ] Existing behavior was preserved where required.
- [ ] Behavioral tests remained unchanged during implementation and refactoring.
- [ ] No tests were deleted, disabled, weakened, or bypassed.
- [ ] No test-specific implementation shortcuts were introduced.
- [ ] Refactoring occurred only while the complete test suite was passing.
- [ ] All applicable quality checks were executed successfully.

## Non-Negotiable Rules

- Never write production code during behavioral test development.
- Never interleave behavioral test development with implementation.
- Never treat missing production code as a blocker during RED.
- Never require tests to compile or execute successfully before implementation begins.
- Never modify tests to accommodate production code.
- Never delete, disable, weaken, or bypass a failing test.
- Never introduce functionality not required by the specification.
- If the specification or behavioral tests require correction after implementation begins, return to the behavioral testing phase and reestablish the executable specification before resuming implementation.

**The specification defines the tests. The tests constrain the implementation. The implementation does not redefine the tests.**