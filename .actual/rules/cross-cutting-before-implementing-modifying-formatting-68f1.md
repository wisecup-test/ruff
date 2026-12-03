---
version: 2
name: cross-cutting-before-implementing-modifying-formatting-68f1
description: "ruff_formatter Library Adoption for AST Node Formatting: Before Implementing Modifying Formatting Components That"
metadata:
  actual:
    adr_id: 68f1dcd8-cd3c-41ae-9d88-f9a0f1f4907c
    status: accepted
    candidate_group_id: 7dfbb7cf-ead7-44b7-bb86-8ad84da5ae0f
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/pattern/**
---

# ruff_formatter Library Adoption for AST Node Formatting: Before Implementing Modifying Formatting Components That

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/pattern/**`.

These rules are ALWAYS ACTIVE for:
- All AST node formatting implementations within syntax formatting modules.
- Formatting logic handling expressions, patterns, and compound syntax tree elements.

### Rules

- **R-68F1DCD8-001** MUST: Before implementing or modifying formatting components that depend on ruff_formatter or related workspace dependencies, consumers MUST inspect the repository lock artifact to verify the exact resolved dependency versions.

### Verify

- test -f "$(find . -maxdepth 2 -name '*lock*' -print -quit)" && echo 'Verification: Repository lock artifact confirmed'
- echo 'Discover the project build tool from repository configuration and execute formatting test suites'
- echo 'Discover the project build tool from repository configuration and execute code quality checks'

**Accept when:**

- The repository lock artifact is validated and dependency versions for formatting modules are verified.
- All test suites for syntax tree node formatting pass without errors or layout regressions.
- All AST node formatting implementations route output through ruff_formatter primitives and handle dangling comments.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing formatting passes across expression and pattern syntax tree nodes.
- Verified by: Peer code review verifying adherence to ruff_formatter abstractions and explicit dangling comment preservation.
- Violation handling: Pull requests implementing ad-hoc string formatting or omitting dangling comment handling are rejected during review and blocked by automated checks.
- Exception process: Exceptions to standard formatting rules require written architectural rationale and explicit sign-off from the compiler and formatting engineering leads.
</enforcement>
