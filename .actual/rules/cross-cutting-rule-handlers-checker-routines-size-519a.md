---
version: 2
name: cross-cutting-rule-handlers-checker-routines-size-519a
description: "SmallVec Stack-Allocated Collection Adoption for AST Analysis: Rule Handlers Checker Routines Size Smallvec"
metadata:
  actual:
    adr_id: 519ae5ce-ed42-494b-b067-e8ddbb58c9d3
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

# SmallVec Stack-Allocated Collection Adoption for AST Analysis: Rule Handlers Checker Routines Size Smallvec

Scope: applies to `crates/ruff_linter/src/checkers/ast/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Abstract syntax tree checker infrastructure modules and rule inspection routines that accumulate transient collections during traversal passes.
- Rule analysis handlers producing diagnostic lists, comment suppression checks, and syntax annotation inspections.

### Rules

- **R-519AE5CE-001** SHOULD: Rule handlers and checker routines SHOULD size SmallVec inline capacity based on measured common-case diagnostic and element frequency rather than exceeding expected stack margins.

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
