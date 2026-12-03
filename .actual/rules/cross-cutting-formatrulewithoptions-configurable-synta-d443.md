---
version: 2
name: cross-cutting-formatrulewithoptions-configurable-synta-d443
description: "Adoption of ruff_formatter::FormatRuleWithOptions for Configurable Syntax Formatting: Implementations Provide Companion Helper Methods Rule"
metadata:
  actual:
    adr_id: d443bbaf-18d1-4750-b702-8695a9711ff1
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

# Adoption of ruff_formatter::FormatRuleWithOptions for Configurable Syntax Formatting: Implementations Provide Companion Helper Methods Rule

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/other/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of abstract syntax tree formatting rules that accept configurable formatting options.
- Syntax tree node and expression layout formatting modules.

### Rules

- **R-D443BBAF-001** MAY: Implementations MAY provide companion helper methods on rule types to construct options-configured formatters for nested syntax elements.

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
