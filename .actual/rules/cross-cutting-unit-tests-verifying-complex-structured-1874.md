---
version: 2
name: cross-cutting-unit-tests-verifying-complex-structured-1874
description: "Insta Snapshot Testing for Unit Test Verification: Unit Tests Verifying Complex Structured Data"
metadata:
  actual:
    adr_id: 18743b14-b270-4448-af75-60ecdbdaaec2
    status: accepted
    candidate_group_id: 979171dc-aea8-409d-b5be-c4abdd17330d
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Insta Snapshot Testing for Unit Test Verification: Unit Tests Verifying Complex Structured Data

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test suites verifying parser syntax trees, expressions, and token streams.
- Unit test suites verifying lexer output tokens, indentation tracking, and lexical diagnostics.
- Test cases requiring full structural verification of complex nested diagnostic error types.

### Rules

- **R-18743B14-001** MUST: Unit tests verifying complex structured data, token streams, syntax trees, and structured diagnostic errors MUST use insta snapshot assertions to validate complete structural output against persisted snapshots.

### Verify

- Discover the workspace dependency manifest and inspect the build tool to determine the designated unit test execution command.
- Execute the project test command with snapshot verification flags to ensure all generated outputs match accepted snapshot artifacts.

**Accept when:**

- All unit tests execute successfully with zero snapshot mismatches against committed snapshot references.
- No untracked, pending, or unreviewed snapshot artifacts remain in the working tree after running the test suite.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing the project test runner in strict snapshot verification mode.
- Verified by: Mandatory code review policies requiring inspectable diffs for any modified or newly added snapshot files.
- Violation handling: Pull request workflows fail immediately if snapshot assertions detect discrepancies against committed artifacts.
- Violation handling: Code review rejection occurs when snapshot diffs contain unverified regressions or platform-dependent output artifacts.
- Exception process: Exceptions for non-snapshot testing of complex structures require team review demonstrating that snapshot fixtures are unsuited to the specific output domain.
- Exception process: Temporary test skips or waivers must be documented with an issue link and approved by senior maintainers.
</enforcement>
