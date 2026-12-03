---
version: 2
name: cross-cutting-when-adopting-updating-versioned-depende-e24b
description: "Parameterized Unit Testing via test_case: When Adopting Updating Versioned Dependencies Consumers"
metadata:
  actual:
    adr_id: e24ba562-1f24-4e5f-9b37-e19a1d8e9329
    status: accepted
    candidate_group_id: eade9d53-f96b-43c7-a535-384205d19443
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Parameterized Unit Testing via test_case: When Adopting Updating Versioned Dependencies Consumers

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test suites and test modules verifying linter rules, syntax parsing, and diagnostic reporting.
- Test cases requiring multiple input configurations or fixture evaluation against common execution harnesses.

### Rules

- **R-E24BA562-001** MUST: When adopting or updating versioned dependencies, consumers MUST inspect the project lock file to resolve and bind against the exact resolved version.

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
