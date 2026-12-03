---
version: 2
name: cross-cutting-lineranges-source-coordinate-line-bounda-bc11
description: "Adoption of ruff_source_file::LineRanges for Source Coordinate and Line Boundary Resolution: Components Inspecting Ast Node Indentation Comment"
metadata:
  actual:
    adr_id: bc11663e-670c-443c-b7e2-306a1f8e1d03
    status: accepted
    candidate_group_id: 45435a01-63a2-4296-bb8a-55be29071f82
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/comments/**
      - src/docstrings/**
      - src/rules/**
---

# Adoption of ruff_source_file::LineRanges for Source Coordinate and Line Boundary Resolution: Components Inspecting Ast Node Indentation Comment

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/comments/**`, `crates/ruff_linter/src/docstrings/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All linter rules inspecting source line boundaries, token spans, indentation, or comment positioning.
- Source-file analysis and comment extraction utilities operating on syntax trees or source buffers.

### Rules

- **R-BC11663E-001** SHOULD: Components inspecting AST node indentation or comment placements SHOULD invoke LineRanges trait methods on existing source locator abstractions rather than recomputing line tables.

### Verify

- echo "Discover and run the project test suite using the configured build tool"
- echo "Discover and run static analysis verification using repository configuration"

**Accept when:**

- All rule test cases and snapshot validations pass without line range or coordinate calculation errors.
- Static analysis and compilation checks verify that no rule modules invoke unapproved ad-hoc line-splitting routines.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test workflows verifying rule behavior and snapshot outputs.
- Verified by: Peer code review ensuring new lint rules use the standard LineRanges trait for source coordinates.
- Violation handling: Pull requests introducing manual line calculation or unapproved string splitting will be blocked until refactored to use LineRanges.
- Exception process: Exceptions for specialized source processing routines require explicit review and architectural approval from project maintainers.
</enforcement>
