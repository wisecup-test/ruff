---
version: 2
name: cross-cutting-python-source-text-parsing-across-c16a
description: "ruff_python_parser Module Adoption for Python Source Parsing: Python Source Text Parsing Across Rule"
metadata:
  actual:
    adr_id: c16a90ca-1c2b-4356-93be-49af5c4420d7
    status: accepted
    candidate_group_id: f6bce8d9-1b81-4322-b0ea-b045f5bf81b0
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_parser Module Adoption for Python Source Parsing: Python Source Text Parsing Across Rule

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All rule implementations, AST visitors, autofix routines, and unit tests requiring parsed Python source code, AST suites, or token streams.

### Rules

- **R-C16A90CA-001** MUST: Python source text parsing across rule evaluation modules, autofix routines, and test fixtures MUST use the ruff_python_parser library via the parse_module interface to generate abstract syntax tree suites and token streams.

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
