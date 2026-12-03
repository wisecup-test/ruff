---
version: 2
name: cross-cutting-formatrulewithoptions-configurable-synta-a13c
description: "Adoption of ruff_formatter::FormatRuleWithOptions for Configurable Syntax Formatting: Formatting Rules Not Thread Configuration Options"
metadata:
  actual:
    adr_id: a13c9495-e433-4bbd-aa0e-f6ae0ca6710e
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

# Adoption of ruff_formatter::FormatRuleWithOptions for Configurable Syntax Formatting: Formatting Rules Not Thread Configuration Options

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of abstract syntax tree formatting rules that accept configurable formatting options.
- Syntax tree node and expression layout formatting modules.

### Rules

- **R-A13C9495-001** MUST_NOT: Formatting rules MUST_NOT thread configuration options via ad-hoc function arguments outside the options structure defined by the format rule contract.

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
