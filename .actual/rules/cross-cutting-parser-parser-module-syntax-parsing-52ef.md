---
version: 2
name: cross-cutting-parser-parser-module-syntax-parsing-52ef
description: "Adoption of crate::parser::Parser Module for Syntax Parsing: When External Dependencies Token Abstractions Such"
metadata:
  actual:
    adr_id: 52ef7eaf-c6b9-4b10-9865-abc336292d77
    status: accepted
    candidate_group_id: 0159119f-865c-4ba0-9bff-71b2a68bb4b2
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adoption of crate::parser::Parser Module for Syntax Parsing: When External Dependencies Token Abstractions Such

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of syntax parsing routines, parser progress monitors, and public syntax tree generation entrypoints within the parser package.

### Rules

- **R-52EF7EAF-001** MUST: When external dependencies or token abstractions such as ruff_python_ast::token::Tokens are versioned, consumers MUST discover the project manifest and resolve the exact locked version from the lock artifact prior to modifying parser token contracts.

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
