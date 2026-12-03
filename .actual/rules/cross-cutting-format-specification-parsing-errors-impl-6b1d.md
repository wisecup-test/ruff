---
version: 2
name: cross-cutting-format-specification-parsing-errors-impl-6b1d
description: "Standard FromStr Parsing and FormatSpec Modeling in Internal Literal Module: Format Specification Parsing Errors Implement Standard"
metadata:
  actual:
    adr_id: 6b1ddf97-f453-43a8-98db-83340e0953f2
    status: accepted
    candidate_group_id: 7e7e8d76-b9db-4d24-9c68-b21025d99401
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_literal
    paths:
      - src/**
---

# Standard FromStr Parsing and FormatSpec Modeling in Internal Literal Module: Format Specification Parsing Errors Implement Standard

Scope: applies to `crates/ruff_python_literal/src/**`.

These rules are ALWAYS ACTIVE for:
- Parsing routines handling literal format specifications and placeholder extraction within literal evaluation modules.

### Rules

- **R-6B1DDF97-001** MUST: Format specification parsing errors MUST implement the standard error trait and return dedicated enumerations reflecting specific syntactic failures rather than generic error representations.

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
