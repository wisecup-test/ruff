---
version: 2
name: cross-cutting-rule-implementations-not-instantiate-hea-a0ac
description: "SmallVec Stack-Allocated Collection Adoption for AST Analysis: Rule Implementations Not Instantiate Heap Allocated"
metadata:
  actual:
    adr_id: a0ac9a75-7712-4c0e-bae6-075aee70aad8
    status: accepted
    candidate_group_id: 468a5104-cb35-4e9a-a0dd-accdf31470e3
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/**
      - src/rules/**
---

# SmallVec Stack-Allocated Collection Adoption for AST Analysis: Rule Implementations Not Instantiate Heap Allocated

Scope: applies to `crates/ruff_linter/src/checkers/ast/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Abstract syntax tree checker infrastructure modules and rule inspection routines that accumulate transient collections during traversal passes.
- Rule analysis handlers producing diagnostic lists, comment suppression checks, and syntax annotation inspections.

### Rules

- **R-A0AC9A75-001** MUST_NOT: Rule implementations MUST NOT instantiate heap-allocated dynamic vector types for transient AST node collections when the expected element count is within typical inline bounds.

### Verify

- # Discover the workspace build runner from the dependency manifest and execute the test suite ${PROJECT_TEST_RUNNER} test
- # Discover the workspace linter from configuration and execute static analysis checks ${PROJECT_LINTER} check

**Accept when:**

- All abstract syntax tree traversal and linting rule tests pass without regressions.
- Static analysis verification confirms no forbidden dynamic heap vector instantiations on designated hot paths.
- Benchmark evaluations verify zero heap allocation churn for rule execution flows within inline capacity thresholds.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated testing and build validation pipelines.
- Verified by: Architectural and peer code review on all rule implementations and syntax tree checker modules.
- Violation handling: Automated continuous integration pipeline failure upon test or static analysis violation.
- Violation handling: Rejection of pull requests introducing unbounded dynamic heap vectors into hot syntax tree inspection routines.
- Exception process: Submit an architectural deviation request detailing external API constraints that preclude SmallVec, requiring maintainer approval before merging.
</enforcement>
