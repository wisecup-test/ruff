---
version: 2
name: cross-cutting-syntax-tree-structures-formatting-compon-2800
description: "Adopt ruff_text_size TextRange for Source Span Representation: Syntax Tree Structures Formatting Components Not"
metadata:
  actual:
    adr_id: 2800dd89-eb27-4916-bcf9-7d553a0ecac2
    status: accepted
    candidate_group_id: 402b0d61-ef58-45d3-9274-d01391d82018
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/other/**
---

# Adopt ruff_text_size TextRange for Source Span Representation: Syntax Tree Structures Formatting Components Not

Scope: applies to `crates/ruff_python_formatter/src/comments/**`, `crates/ruff_python_formatter/src/other/**`.

These rules are ALWAYS ACTIVE for:
- Syntax node definitions, comment association mechanisms, and formatting rules requiring source code span tracking.

### Rules

- **R-2800DD89-001** MUST_NOT: Syntax tree structures and formatting components MUST_NOT define custom byte-range tuples or ad-hoc integer offset pairs in place of ruff_text_size TextRange.

### Verify

- Discover the workspace build and test execution entry points from the project repository and run all unit and integration test suites.
- Discover the project static analysis and linting verification runner and execute checks across all crates consuming text span primitives.

**Accept when:**

- All unit tests exercising syntax node equality, comment mapping, and text range calculations pass without errors.
- Static analysis confirms consistent usage of the adopted text range type across syntax and formatting modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executed on pull requests.
- Verified by: Peer code review verifying adherence to canonical text coordinate representations.
- Violation handling: Pull requests introducing divergent text range types or ad-hoc integer offsets will be blocked until refactored.
- Exception process: Exceptions require documented architectural justification and formal approval from the compiler engineering maintainers.
</enforcement>
