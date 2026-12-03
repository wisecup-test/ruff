---
version: 2
name: cross-cutting-formatcontext-formatting-state-managemen-7e49
description: "Adoption of ruff_formatter::FormatContext for Formatting State Management: Specialized Syntax Normalizers Wrap Ruff Formatter"
metadata:
  actual:
    adr_id: 7e490286-6e30-4dba-8373-01a28fd7a234
    status: accepted
    candidate_group_id: 51cd411d-3026-4b39-9165-8d5af95e4b8f
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/other/**
      - src/string/**
---

# Adoption of ruff_formatter::FormatContext for Formatting State Management: Specialized Syntax Normalizers Wrap Ruff Formatter

Scope: applies to `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/string/**`.

These rules are ALWAYS ACTIVE for:
- Syntax formatting modules responsible for transforming, normalizing, or structuring language elements
- Subroutines that query layout configuration, comment placement, or formatting state

### Rules

- **R-7E490286-001** MAY: Specialized syntax normalizers MAY wrap ruff_formatter::FormatContext with domain-specific AST inspection helpers when delegating to sub-handlers.

### Verify

- Discover and execute the project test runner for syntax formatting modules.
- Discover and execute the repository static analysis and linting scripts to verify compliance with context conventions.

**Accept when:**

- All syntax formatting test suites execute successfully with format context integration.
- Repository verification and static analysis checks pass with zero violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executed during continuous integration covering formatting modules
- Verified by: Peer code review mandatory for changes modifying syntax formatting or layout routines
- Violation handling: Pull requests introducing uncoordinated formatting state or bypassing the shared format context are blocked during code review
- Violation handling: Automated test failures in formatting verification reject the proposed changes
- Exception process: Exceptions require documented architectural review demonstrating that the routine operates independently of formatting layout state and configuration.
</enforcement>
