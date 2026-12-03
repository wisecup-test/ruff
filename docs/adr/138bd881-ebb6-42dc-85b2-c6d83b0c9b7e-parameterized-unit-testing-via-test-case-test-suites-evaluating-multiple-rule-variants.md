---
version: 2
name: 138bd881-ebb6-42dc-85b2-c6d83b0c9b7e-parameterized-unit-testing-via-test-case-test-suites-evaluating-multiple-rule-variants
description: "Parameterized Unit Testing via test_case: Test Suites Evaluating Multiple Rule Variants"
metadata:
  actual:
    adr_id: 138bd881-ebb6-42dc-85b2-c6d83b0c9b7e
    status: accepted
    candidate_group_id: eade9d53-f96b-43c7-a535-384205d19443
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Parameterized Unit Testing via test_case: Test Suites Evaluating Multiple Rule Variants

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Multiple modules within the codebase require rigorous testing across dozens of rule permutations, syntax variations, and edge cases with identical verification flows.
- Authoring individual test functions for each input variation introduces significant boilerplate, degrades test suite readability, and complicates consistent diagnostic assertion.
- The codebase adopts the test_case attribute macro to parameterize test execution against shared validation routines.

## Problem Statement

Testing large numbers of rule codes, syntactic scenarios, and file fixtures using standalone test functions creates severe code duplication in test harnesses and increases maintenance friction across verification suites. A standardized, declarative mechanism is needed to execute parameterized inputs against common diagnostic and assertion pathways without duplicating test harness logic.

## Decision

- **R-138BD881-001** MUST: Test suites evaluating multiple rule variants, syntactic permutations, or fixture inputs against a shared assertion harness MUST use the test_case attribute macro to declare parameterized test cases.

## Policy Block

In scope:

- Unit test suites and test modules verifying linter rules, syntax parsing, and diagnostic reporting.
- Test cases requiring multiple input configurations or fixture evaluation against common execution harnesses.

Out of scope:

- Integration tests requiring external process spawning or end-to-end environment isolation.
- Isolated unit tests evaluating idiosyncratic behavior that requires distinct setup steps or non-uniform assertions.

Exceptions:

- **EXC-39-001** A test scenario requires custom setup or environment conditioning that cannot be represented within attribute macro parameter arguments.
  Approval: Testing strategy maintainers
  Documentation: Document the setup requirements inline within the standalone test function.

## Rationale

- Declarative parameterization via test_case centralizes test execution and assertion logic, ensuring uniform diagnostic validation across all rule variants.
- The pattern significantly reduces code duplication across test modules, maintaining clean and maintainable test files despite large test case counts.
- Static analysis across dozens of test suites confirms widespread and consistent use of test_case for rule verification and diagnostic assertion.

## Consequences

Positive:

- Dramatically reduces boilerplate test code across modules with extensive rule coverage.
- Ensures consistent assertion and snapshot behavior across all parameterized test scenarios.
- Simplifies adding new test cases and fixtures by requiring only a single declarative attribute annotation.

Negative:

- Introduces an external macro dependency that must be maintained and tracked in lock files.
- Heavy use of attribute macros can marginally increase test compilation times.
- Debugging macro expansion failures can be more complex than debugging plain function calls.

## Alternatives

- Individual standalone test functions for each test case and fixture (rejected)
  Rejected because: Results in extreme code duplication across test suites and makes updating test harness logic cumbersome and error-prone.
  When valid: Valid only when test setup or assertions differ completely between test cases.
- Loop-based test iteration within a single test function body (rejected)
  Rejected because: A failure on an early iteration prevents subsequent cases from executing and obfuscates failure attribution in test reporting.
  When valid: Valid when generating dynamic inputs programmatically that cannot be known at compile time.

## Risks

- Macro compilation overhead accumulating across large parameterized test suites.
  Mitigation: Group related test cases logically and avoid excessive duplication of identical execution pathways.
  Owner: engineering team
- Subtle breaking changes in macro syntax across dependency version upgrades.
  Mitigation: Strictly adhere to lock-file version grounding before updating dependencies and running verification suites.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct test functions to accept input parameters and delegate immediately to shared validation harnesses that return standard result types.
- Organize fixture paths and parameter values consistently so that test runner output clearly identifies the failing parameter combination.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution configuration from the project repository manifest and run the unit test verification suite.
- Inspect the test runner execution output to verify that all parameterized cases expand into distinct executable tests.

Accept when:

- All parameterized test cases execute successfully and pass their diagnostic assertions.
- No redundant standalone test functions remain for test scenarios sharing identical validation flow.

## Enforcement

- Verified by: Automated continuous integration test execution checking all unit test suites.
- Verified by: Peer code review verifying that repetitive test cases utilize the parameterized macro convention.
- Violation handling: Pull requests introducing redundant test boilerplate or manual loops instead of parameterized tests must be flagged during review and refactored before merging.
- Exception process: Exceptions must be documented in the test module with rationale explaining why parameterization via the adopted macro is infeasible, subject to reviewer approval.
