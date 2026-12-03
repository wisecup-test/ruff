---
version: 2
name: cross-cutting-tests-evaluating-types-implementing-cust-ce37
description: "Insta Snapshot Testing for Unit Test Verification: Tests Evaluating Types Implementing Custom Display"
metadata:
  actual:
    adr_id: ce37cd8d-95ab-456b-bd88-d09b8db338d7
    status: accepted
    candidate_group_id: 979171dc-aea8-409d-b5be-c4abdd17330d
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Insta Snapshot Testing for Unit Test Verification: Tests Evaluating Types Implementing Custom Display

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test suites verifying parser syntax trees, expressions, and token streams.
- Unit test suites verifying lexer output tokens, indentation tracking, and lexical diagnostics.
- Test cases requiring full structural verification of complex nested diagnostic error types.

### Rules

- **R-CE37CD8D-001** MUST: Tests evaluating types implementing custom display formatting MUST use assert_snapshot!, whereas tests evaluating complex structures without custom display implementations MUST use assert_debug_snapshot!.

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
