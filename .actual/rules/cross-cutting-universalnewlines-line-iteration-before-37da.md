---
version: 2
name: cross-cutting-universalnewlines-line-iteration-before-37da
description: "Adoption of ruff_source_file::UniversalNewlines for Line Iteration: Before Implementing Updating Components That Depend"
metadata:
  actual:
    adr_id: 37da6f57-8148-470d-b0cd-5ed199ff82c1
    status: accepted
    candidate_group_id: fed81762-525b-49e4-b473-c77b1d7eaf97
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# Adoption of ruff_source_file::UniversalNewlines for Line Iteration: Before Implementing Updating Components That Depend

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Rule implementations analyzing multi-line source text, statements, comments, or docstrings.
- Physical line checkers and line length evaluators.
- Shared syntax and formatting helper routines that traverse source lines.

### Rules

- **R-37DA6F57-001** MUST: Before implementing or updating components that depend on ruff_source_file::UniversalNewlines, the consumer MUST inspect the workspace dependency manifest and resolution artifact to resolve the exact locked version of the library.

### Verify

- echo "Discover and execute the repository unit and integration test suite to validate rule behavior across line ending variations"
- echo "Discover and run the repository linter and static analysis checks to ensure compliance with universal newline iterator usage"

**Accept when:**

- All rule verification tests pass without regression across files formatted with different newline conventions.
- No instances of manual newline character splitting exist within rule implementations and helper modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites verifying rule diagnostics on varied source line endings.
- Verified by: Code review checks validating that line splitting logic imports the shared universal newline module.
- Violation handling: Pull requests containing unauthorized manual line-splitting or non-standard newline parsing will be blocked.
- Violation handling: Existing non-compliant call sites must be refactored to use the universal newline iterator before merging.
- Exception process: Architectural review and written approval by the core maintainers documented in the module header.
</enforcement>
