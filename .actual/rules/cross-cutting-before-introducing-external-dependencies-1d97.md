---
version: 2
name: cross-cutting-before-introducing-external-dependencies-1d97
description: "Standard FromStr Parsing and FormatSpec Modeling in Internal Literal Module: Before Introducing External Dependencies Modifying Parsing"
metadata:
  actual:
    adr_id: 1d973429-743e-4a40-9735-3d8c6a1bb23a
    status: accepted
    candidate_group_id: 7e7e8d76-b9db-4d24-9c68-b21025d99401
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_literal
    paths:
      - src/**
---

# Standard FromStr Parsing and FormatSpec Modeling in Internal Literal Module: Before Introducing External Dependencies Modifying Parsing

Scope: applies to `crates/ruff_python_literal/src/**`.

These rules are ALWAYS ACTIVE for:
- Parsing routines handling literal format specifications and placeholder extraction within literal evaluation modules.

### Rules

- **R-1D973429-001** MUST: Before introducing external dependencies or modifying parsing contracts that rely on external libraries, developers MUST inspect the repository lock artifact to verify the exact resolved version and adhere to its published API specification.

### Verify

- Discover the workspace test runner from the repository manifest and execute unit test suites covering the format parsing module.
- Discover and run the project static analysis and linting verification scripts to ensure standard trait conformance.

**Accept when:**

- All unit tests exercising format string parsing, static specifiers, and dynamic placeholder extractions pass without regression.
- Standard error trait implementations compile and correctly represent all invalid format string syntax conditions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and code review verification.
- Violation handling: Pull requests introducing unvalidated format string parsing or bypassing standard error traits are blocked until corrected.
- Exception process: Architectural review and consensus documented via an issue tracking ticket prior to merge.
</enforcement>
