---
version: 2
name: cross-cutting-lexer-sub-lexical-string-processors-cc07
description: "ruff_python_ast StringFlags Adoption for Lexical Token Metadata: Lexer Sub Lexical String Processors Use"
metadata:
  actual:
    adr_id: cc07d2bd-0d7b-48a3-8856-c0d9eb1787ee
    status: accepted
    candidate_group_id: dccfe761-aeee-4e77-82bd-846a0e3bf4e8
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# ruff_python_ast StringFlags Adoption for Lexical Token Metadata: Lexer Sub Lexical String Processors Use

Scope: applies to `crates/ruff_python_parser/src/**`.

These rules are ALWAYS ACTIVE for:
- Lexical analysis token generation and string scanning modules.
- Interpolated string parsing and string modifier handling routines.

### Rules

- **R-CC07D2BD-001** MUST: The lexer and sub-lexical string processors MUST use the shared ruff_python_ast::StringFlags bitflag contract from the ruff_python_ast module to encode string prefix, quote style, and lexical string modifier metadata.

### Verify

- Discover the workspace build and test runner from the project manifest and execute the test suite targeting the lexical analysis package.
- Execute the repository's configured static analyzer and linter via the workspace task discovery mechanism to ensure no duplicate flag definitions are introduced.

**Accept when:**

- All unit tests and snapshot regression suites for lexical token scanning pass with zero errors.
- Static verification confirms token construction references the centralized AST flag definitions without compilation errors or type mismatches.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing unit and snapshot verification for lexical token output.
- Verified by: Peer code review confirming adherence to centralized flag contracts across parsing submodules.
- Violation handling: Pull requests introducing private string flag representations or bypassing centralized flag contracts are rejected during code review and fail automated verification.
- Exception process: Architecture review and technical lead approval documented via an explicit amendment to this decision record prior to introducing alternative token flag architectures.
</enforcement>
