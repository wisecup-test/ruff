---
version: 2
name: cross-cutting-before-introducing-modifying-code-that-2b3a
description: "ruff_python_parser Module Adoption for Python Source Parsing: Before Introducing Modifying Code That Interacts"
metadata:
  actual:
    adr_id: 2b3a28b0-482f-47c7-8ca4-6d84a47e60f3
    status: accepted
    candidate_group_id: f6bce8d9-1b81-4322-b0ea-b045f5bf81b0
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_parser Module Adoption for Python Source Parsing: Before Introducing Modifying Code That Interacts

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All rule implementations, AST visitors, autofix routines, and unit tests requiring parsed Python source code, AST suites, or token streams.

### Rules

- **R-2B3A28B0-001** MUST: Before introducing or modifying code that interacts with the parser library, developers MUST inspect the repository dependency resolution artifact to verify the exact resolved version and ensure that all invoked parser structures match that authoritative definition.

### Verify

- Discover and execute the repository unit test suite configured in the project workspace manifest to validate parser integration and AST traversal tests.
- Discover and invoke the project linter and static verification harness to confirm compliance with workspace module dependency boundaries.

**Accept when:**

- All unit tests exercising parse_module and downstream rule evaluations complete with zero failures.
- Workspace dependency verification confirms all AST parsing logic routes exclusively through ruff_python_parser.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test passes executing workspace unit tests and AST inspection suites.
- Verified by: Automated architecture boundary checks verifying that rule modules depend solely on the approved parser module for syntax trees.
- Violation handling: Pull requests introducing duplicate parsers or unapproved AST generation mechanisms will be blocked by continuous integration checks.
- Exception process: Exceptions require formal architectural review and approval by the engineering maintainers, documented in an amendment record.
</enforcement>
