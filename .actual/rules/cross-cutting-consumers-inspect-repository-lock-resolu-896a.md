---
version: 2
name: cross-cutting-consumers-inspect-repository-lock-resolu-896a
description: "Insta Snapshot Testing for Unit Test Verification: Consumers Inspect Repository Lock Resolution Artifact"
metadata:
  actual:
    adr_id: 896ae7de-1351-42e2-8b6b-c0d27cf8d429
    status: accepted
    candidate_group_id: 979171dc-aea8-409d-b5be-c4abdd17330d
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Insta Snapshot Testing for Unit Test Verification: Consumers Inspect Repository Lock Resolution Artifact

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Unit test suites verifying parser syntax trees, expressions, and token streams.
- Unit test suites verifying lexer output tokens, indentation tracking, and lexical diagnostics.
- Test cases requiring full structural verification of complex nested diagnostic error types.

### Rules

- **R-896AE7DE-001** MUST: Consumers MUST inspect the repository lock or resolution artifact to determine the exact resolved version of the snapshot testing library and confirm API availability against that exact version's documentation before implementing snapshot tests.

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
