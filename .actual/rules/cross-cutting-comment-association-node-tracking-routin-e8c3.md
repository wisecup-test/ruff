---
version: 2
name: cross-cutting-comment-association-node-tracking-routin-e8c3
description: "Adoption of ruff_python_ast for Formatter Syntax Representation and Node Keying: Comment Association Node Tracking Routines Reference"
metadata:
  actual:
    adr_id: e8c396ea-7755-4ac0-87f7-16a08148c31e
    status: accepted
    candidate_group_id: 8f1b7425-30ce-40e7-bd34-32a43c72ad7a
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/statement/**
---

# Adoption of ruff_python_ast for Formatter Syntax Representation and Node Keying: Comment Association Node Tracking Routines Reference

Scope: applies to `crates/ruff_python_formatter/src/comments/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Statement formatting implementations and AST traversal visitors.
- Comment association engines and node reference keying mechanisms.

### Rules

- **R-E8C396EA-001** MUST: Comment association and node tracking routines MUST reference abstract syntax tree nodes through AnyNodeRef reference wrappers wrapped in pointer-identity equality keys rather than by cloning or performing structural value comparisons.

### Verify

- bash -c 'eval "${PROJECT_TEST_COMMAND:-echo \"Execute test suite discovered from repository manifest\"}"'
- bash -c 'eval "${PROJECT_LINT_COMMAND:-echo \"Execute linter discovered from repository manifest\"}"'

**Accept when:**

- All unit tests verifying AST node reference equality, hashing, and statement formatting pass without regressions.
- Static analysis confirms that statement formatting routines consume canonical AST definitions from the adopted library without duplicate data models.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated unit and integration test suites verifying node reference equality, hashing, and statement formatting behavior.
- Verified by: Peer code review ensuring formatter routines consume canonical AST models rather than ad-hoc syntax representations.
- Violation handling: Rejection of pull requests that duplicate AST node representations or introduce value-based equality keys for node comment mapping.
- Violation handling: Build failure on regressions in AST node reference equality or formatting verification tests.
- Exception process: Architectural review and consensus are required before introducing alternative AST structures or non-standard reference key strategies.
</enforcement>
