---
version: 2
name: cross-cutting-test-suites-evaluating-multiple-rule-138b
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

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test suites and test modules verifying linter rules, syntax parsing, and diagnostic reporting.
- Test cases requiring multiple input configurations or fixture evaluation against common execution harnesses.

### Rules

- **R-138BD881-001** MUST: Test suites evaluating multiple rule variants, syntactic permutations, or fixture inputs against a shared assertion harness MUST use the test_case attribute macro to declare parameterized test cases.

### Verify

- Discover the workspace build and test execution configuration from the project repository manifest and run the unit test verification suite.
- Inspect the test runner execution output to verify that all parameterized cases expand into distinct executable tests.

**Accept when:**

- All parameterized test cases execute successfully and pass their diagnostic assertions.
- No redundant standalone test functions remain for test scenarios sharing identical validation flow.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test execution checking all unit test suites.
- Verified by: Peer code review verifying that repetitive test cases utilize the parameterized macro convention.
- Violation handling: Pull requests introducing redundant test boilerplate or manual loops instead of parameterized tests must be flagged during review and refactored before merging.
- Exception process: Exceptions must be documented in the test module with rationale explaining why parameterization via the adopted macro is infeasible, subject to reviewer approval.
</enforcement>
