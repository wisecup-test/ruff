---
version: 2
name: cross-cutting-test-suites-verifying-rule-violations-189a
description: "ruff_python_parser Module Adoption for Python Source Parsing: Test Suites Verifying Rule Violations Branch"
metadata:
  actual:
    adr_id: 189a2fd4-1430-4296-9beb-0c1b4bdc0605
    status: accepted
    candidate_group_id: f6bce8d9-1b81-4322-b0ea-b045f5bf81b0
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ruff_python_parser Module Adoption for Python Source Parsing: Test Suites Verifying Rule Violations Branch

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All rule implementations, AST visitors, autofix routines, and unit tests requiring parsed Python source code, AST suites, or token streams.

### Rules

- **R-189A2FD4-001** SHOULD: Test suites verifying rule violations, branch counting, and syntax transformations SHOULD invoke parse_module within localized test helper routines to derive AST suites and token sequences from inline test cases.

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
