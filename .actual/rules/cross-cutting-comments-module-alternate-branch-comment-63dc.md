---
version: 2
name: cross-cutting-comments-module-alternate-branch-comment-63dc
description: "Adoption of crate::comments Module for Alternate Branch Comment Formatting: Statement Formatters Handling Multi Branch Control"
metadata:
  actual:
    adr_id: 63dc6e18-0c70-4e47-8ccd-f743417f9f07
    status: accepted
    candidate_group_id: 530905b4-6485-4bde-ac01-951f400baaed
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/statement/**
---

# Adoption of crate::comments Module for Alternate Branch Comment Formatting: Statement Formatters Handling Multi Branch Control

Scope: applies to `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting implementations for compound statements featuring alternate branches.
- Syntax tree transformations handling comment placement across multi-clause control structures.

### Rules

- **R-63DC6E18-001** MUST: Statement formatters handling multi-branch control flow MUST format leading comments on alternate branches using crate::comments::leading_alternate_branch_comments.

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
