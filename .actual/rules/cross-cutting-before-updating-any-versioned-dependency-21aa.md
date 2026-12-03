---
version: 2
name: cross-cutting-before-updating-any-versioned-dependency-21aa
description: "Adopt ruff_text_size TextRange for Source Span Representation: Before Updating Any Versioned Dependency Consumer"
metadata:
  actual:
    adr_id: 21aaa03f-69b3-4052-9bd1-4d18e8b36f2d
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

# Adopt ruff_text_size TextRange for Source Span Representation: Before Updating Any Versioned Dependency Consumer

Scope: applies to `crates/ruff_python_formatter/src/comments/**`, `crates/ruff_python_formatter/src/other/**`.

These rules are ALWAYS ACTIVE for:
- Syntax node definitions, comment association mechanisms, and formatting rules requiring source code span tracking.

### Rules

- **R-21AAA03F-001** MUST: Before using or updating any versioned dependency, the consumer MUST discover the repository dependency manifest and lock artifact to resolve and verify the exact locked version.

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
