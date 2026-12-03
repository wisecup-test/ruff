---
version: 2
name: cross-cutting-lineranges-source-line-indexing-consumer-7e88
description: "Adoption of ruff_source_file::LineRanges for Source Line Indexing: Consumer Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 7e88650c-f12f-4008-be98-ddde19d803b3
    status: accepted
    candidate_group_id: e16ce1c7-f343-4c8a-896a-2a495b60491d
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/other/**
      - src/statement/**
      - src/string/**
---

# Adoption of ruff_source_file::LineRanges for Source Line Indexing: Consumer Discover Project Dependency Manifest Lock

Scope: applies to `crates/ruff_python_formatter/src/comments/**`, `crates/ruff_python_formatter/src/other/**`, `crates/ruff_python_formatter/src/statement/**`, `crates/ruff_python_formatter/src/string/**`.

These rules are ALWAYS ACTIVE for:
- Source formatting passes requiring line count, line break, or line boundary information.
- Comment and trivia placement routines that inspect surrounding whitespace and blank lines.
- String and expression layout modules computing offsets relative to source lines.

### Rules

- **R-7E88650C-001** MUST: The consumer MUST discover the project dependency manifest and lock artifact to resolve the authoritative version of the source indexing interface before implementation.

### Verify

- Discover the project build and test orchestration configuration and execute the unit and integration test suite.
- Run the project static analysis and linting verification suite to check for unauthorized line-scanning patterns.

**Accept when:**

- All source line boundary and line range queries in formatting passes execute through ruff_source_file::LineRanges without ad-hoc line counting.
- Verification suite passes with zero regressions in formatting, trivia placement, and line range resolution.
- Module imports and trait bounds adhere strictly to the shared source file indexing interface.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks verifying absence of raw newline counting loops in formatting passes.
- Verified by: Automated verification test suites validating line boundary handling and comment positioning.
- Verified by: Peer code reviews on all changes touching formatting and trivia placement modules.
- Violation handling: Code containing ad-hoc newline scanning or bypassing ruff_source_file::LineRanges is rejected in automated verification.
- Violation handling: Violations must be refactored to consume the LineRanges trait before acceptance.
- Exception process: Exceptions require architecture review demonstrating why ruff_source_file::LineRanges cannot fulfill the indexing requirement.
- Exception process: Approved exceptions must document boundary isolation and an eventual unification plan.
</enforcement>
