---
version: 2
name: cross-cutting-source-analysis-passes-comment-processor-fb82
description: "Adoption of ruff_source_file Module for Line and Range Abstractions: Source Analysis Passes Comment Processors Docstring"
metadata:
  actual:
    adr_id: fb82c396-ee75-4108-ad72-fdd5a1150636
    status: accepted
    candidate_group_id: ac23ee03-2a34-4113-8842-cf6349213775
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/comments/**
      - src/docstrings/**
      - src/rules/pycodestyle/**
---

# Adoption of ruff_source_file Module for Line and Range Abstractions: Source Analysis Passes Comment Processors Docstring

Scope: applies to `crates/ruff_linter/src/comments/**`, `crates/ruff_linter/src/docstrings/**`, `crates/ruff_linter/src/rules/pycodestyle/**`.

These rules are ALWAYS ACTIVE for:
- Linter rules that inspect line length, line numbers, or line boundaries
- Comment and docstring parsing passes that compute text ranges or line positions

### Rules

- **R-FB82C396-001** MUST: Source analysis passes, comment processors, docstring handlers, and lint rules MUST use the ruff_source_file internal module for source line indexing and text range calculations rather than implementing custom newline scanning or byte offset slicing.

### Verify

- Discover the workspace test execution directive from project repository metadata and run the test suite covering source file and lint rule modules.
- Discover the project static analysis and formatting directives to verify compliance across all modified modules.

**Accept when:**

- All unit and snapshot test suites covering source line ranges, comment extraction, and rule evaluation pass without regressions.
- All imports of line range and line representation structures resolve to the internal source file module without duplicate line indexing implementations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites
- Verified by: Peer code review for pull requests modifying lint rules or syntax extraction passes
- Violation handling: Rejection of pull requests that implement custom line-splitting or ad-hoc offset calculations
- Violation handling: Required refactoring to adopt shared source file module abstractions prior to merge
- Exception process: Exceptions require documented architectural approval demonstrating why existing line abstractions cannot meet specialized performance or tokenization requirements
</enforcement>
