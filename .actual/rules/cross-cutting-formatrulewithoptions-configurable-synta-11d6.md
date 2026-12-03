---
version: 2
name: cross-cutting-formatrulewithoptions-configurable-synta-11d6
description: "Adoption of ruff_formatter::FormatRuleWithOptions for Configurable Syntax Formatting: Consumer Inspect Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 11d65f6e-7e75-435f-a791-815f8e765b52
    status: accepted
    candidate_group_id: 6553d563-1ef0-4275-8687-a5406df0a585
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/other/**
---

# Adoption of ruff_formatter::FormatRuleWithOptions for Configurable Syntax Formatting: Consumer Inspect Repository Dependency Manifest Lock

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of abstract syntax tree formatting rules that accept configurable formatting options.
- Syntax tree node and expression layout formatting modules.

### Rules

- **R-11D65F6E-001** MUST: The consumer MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version of ruff_formatter before implementing or modifying format rules.

### Verify

- Locate the workspace dependency resolution artifact and verify that the locked version of ruff_formatter matches the active compilation target.
- Run the repository static analysis and test validation suites to confirm all format rule implementations satisfy trait boundaries.

**Accept when:**

- All configurable formatting rules compile against the resolved ruff_formatter::FormatRuleWithOptions definition without signature warnings.
- Automated unit and regression formatting test suites execute successfully across all syntax test cases.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration compile and test passes.
- Verified by: Automated static verification checks during peer review.
- Violation handling: Build failures when trait implementations fail to satisfy ruff_formatter contracts.
- Violation handling: Rejection during peer code review for rules bypassing the options trait.
- Exception process: Submit an architectural variance request documented in code comments explaining why a node formatter cannot adopt the trait.
- Exception process: Approval required from module maintainers.
</enforcement>
