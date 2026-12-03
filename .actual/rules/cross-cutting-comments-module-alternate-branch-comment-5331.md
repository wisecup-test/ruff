---
version: 2
name: cross-cutting-comments-module-alternate-branch-comment-5331
description: "Adoption of crate::comments Module for Alternate Branch Comment Formatting: Multi Branch Statement Formatters Encapsulate Header"
metadata:
  actual:
    adr_id: 53311dc4-6e91-4ce0-8f10-342990d50e67
    status: accepted
    candidate_group_id: 530905b4-6485-4bde-ac01-951f400baaed
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/statement/**
---

# Adoption of crate::comments Module for Alternate Branch Comment Formatting: Multi Branch Statement Formatters Encapsulate Header

Scope: applies to `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting implementations for compound statements featuring alternate branches.
- Syntax tree transformations handling comment placement across multi-clause control structures.

### Rules

- **R-53311DC4-001** SHOULD: Multi-branch statement formatters SHOULD encapsulate branch header comment placement within dedicated branch formatting handlers.

### Verify

- Discover and execute the project test runner across syntax formatter test suites covering compound branch statements.
- Discover and execute the repository format verification script to confirm comment placement adheres to formatting snapshots.

**Accept when:**

- All statement formatter test suites covering compound multi-branch statements pass without regressions.
- Alternate branch comments remain positioned immediately prior to branch headers across automated test snapshots.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing formatter regression suites.
- Verified by: Peer code review verifying compound statement formatting delegates branch comment handling to the designated utility.
- Violation handling: Pull requests exhibiting misplaced branch comments or manual comment slicing will be blocked until refactored to use the central utility.
- Exception process: Exceptions require approval from core formatting maintainers documented in an architecture review issue.
</enforcement>
