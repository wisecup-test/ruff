---
version: 2
name: cross-cutting-token-level-range-whitespace-validations-ea90
description: "ruff_python_trivia Library Adoption for Python Whitespace Classification: Token Level Range Whitespace Validations Lint"
metadata:
  actual:
    adr_id: ea90373e-7539-4fdd-b0a0-e86442d8bfca
    status: accepted
    candidate_group_id: 4592f3da-caa1-49d4-ad1d-ac640ac2cc18
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_trivia Library Adoption for Python Whitespace Classification: Token Level Range Whitespace Validations Lint

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All lint rules, diagnostic checkers, and AST visitor routines that inspect or validate whitespace, trivia, comments, or token spacing.
- Workspace modules performing source text tokenization, logical line generation, or source range locator operations.

### Rules

- **R-EA90373E-001** SHOULD: Token-level and range-level whitespace validations in lint rule checkers SHOULD coordinate is_python_whitespace evaluations directly with source code locator utilities.

### Verify

- Discover and run the project test suite covering lint rules and logical line parsing to verify trivia classification behavior.
- Discover and execute the project compilation and linting verification scripts to ensure uniform dependency usage and rule compliance.

**Accept when:**

- All rule unit tests and integration tests pass without lexical trivia detection regressions.
- No ad-hoc whitespace evaluation logic is implemented within rule modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test execution across the workspace.
- Verified by: Peer code review during rule contribution and modification.
- Violation handling: Pull requests introducing ad-hoc whitespace detection or bypassing ruff_python_trivia will be blocked until refactored.
- Exception process: Architectural exceptions require approval from core maintainers documented in a dedicated issue outlining why Python lexical trivia standards do not apply.
</enforcement>
