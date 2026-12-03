---
version: 2
name: cross-cutting-implementations-parsing-format-specifica-f533
description: "Standard FromStr Parsing and FormatSpec Modeling in Internal Literal Module: Implementations Parsing Format Specifications Encapsulate Static"
metadata:
  actual:
    adr_id: f5330f48-4585-43bc-ae61-39c83f29cc8d
    status: accepted
    candidate_group_id: 7e7e8d76-b9db-4d24-9c68-b21025d99401
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_literal
    paths:
      - src/**
---

# Standard FromStr Parsing and FormatSpec Modeling in Internal Literal Module: Implementations Parsing Format Specifications Encapsulate Static

Scope: applies to `crates/ruff_python_literal/src/**`.

These rules are ALWAYS ACTIVE for:
- Parsing routines handling literal format specifications and placeholder extraction within literal evaluation modules.

### Rules

- **R-F5330F48-001** MUST: Implementations parsing format specifications MUST encapsulate static attributes and dynamic placeholder variants into distinct domain types through standard FromStr and parse interfaces.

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
