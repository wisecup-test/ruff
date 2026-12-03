---
version: 2
name: cross-cutting-parser-parser-module-syntax-parsing-9ff1
description: "Adoption of crate::parser::Parser Module for Syntax Parsing: Public Parsing Functions Not Expose Internal"
metadata:
  actual:
    adr_id: 9ff1dc66-a481-4dbb-a848-b70d281d517c
    status: accepted
    candidate_group_id: 0159119f-865c-4ba0-9bff-71b2a68bb4b2
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adoption of crate::parser::Parser Module for Syntax Parsing: Public Parsing Functions Not Expose Internal

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of syntax parsing routines, parser progress monitors, and public syntax tree generation entrypoints within the parser package.

### Rules

- **R-9FF1DC66-001** MUST_NOT: Public parsing functions MUST NOT expose internal mutable parser state, parser progression counters, or direct crate::parser::Parser instance references to external consumers.

### Verify

- Discover the workspace build and test orchestration commands from repository configuration and execute the parser test suite.
- Run repository static analysis and interface contract checks to verify public API exports remain restricted to designated facade functions.

**Accept when:**

- All parser unit and integration tests covering module and expression parsing pass without error.
- Public parser contracts expose only approved stateless functional entrypoints while internal parser structures remain encapsulated.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and static analysis checks.
- Verified by: Peer code reviews validating parser encapsulation and public API surface constraints.
- Violation handling: Pull requests exposing mutable parser internals or introducing uncoordinated parser entrypoints are blocked until refactored.
- Exception process: Architectural review and documentation approval required before exposing any lower-level parser execution controls.
</enforcement>
