---
version: 2
name: cross-cutting-formatter-implementations-not-define-dup-e60a
description: "Adoption of ruff_python_ast for Formatter Syntax Representation and Node Keying: Formatter Implementations Not Define Duplicate Independent"
metadata:
  actual:
    adr_id: e60ac5e3-abcf-4673-85ae-fac89a966143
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

# Adoption of ruff_python_ast for Formatter Syntax Representation and Node Keying: Formatter Implementations Not Define Duplicate Independent

Scope: applies to `crates/ruff_python_formatter/src/comments/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Statement formatting implementations and AST traversal visitors.
- Comment association engines and node reference keying mechanisms.

### Rules

- **R-E60AC5E3-001** MUST_NOT: Formatter implementations MUST NOT define duplicate or independent abstract syntax tree structures for statements or expressions that exist within ruff_python_ast.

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
