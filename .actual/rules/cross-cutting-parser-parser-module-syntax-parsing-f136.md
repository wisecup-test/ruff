---
version: 2
name: cross-cutting-parser-parser-module-syntax-parsing-f136
description: "Adoption of crate::parser::Parser Module for Syntax Parsing: Parser Configuration Derive Default Behavior Serialization"
metadata:
  actual:
    adr_id: f136508d-0f9c-49d0-9d6c-ea4f2f07c718
    status: accepted
    candidate_group_id: 0159119f-865c-4ba0-9bff-71b2a68bb4b2
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adoption of crate::parser::Parser Module for Syntax Parsing: Parser Configuration Derive Default Behavior Serialization

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of syntax parsing routines, parser progress monitors, and public syntax tree generation entrypoints within the parser package.

### Rules

- **R-F136508D-001** MAY: Parser configuration MAY derive default behavior and serialization traits using standard derive macros on configuration and state structures.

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
