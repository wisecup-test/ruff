---
version: 2
name: cross-cutting-expression-callchainlayout-module-adopti-5bc0
description: "crate::expression::CallChainLayout Module Adoption for Chained Expression Formatting: Expression Formatting Implementations Inspect Preview Flags"
metadata:
  actual:
    adr_id: 5bc0b124-2b5c-4757-a090-3f60ee2866a5
    status: accepted
    candidate_group_id: 7e27aa91-eb7c-420f-8b63-444a2201a686
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
---

# crate::expression::CallChainLayout Module Adoption for Chained Expression Formatting: Expression Formatting Implementations Inspect Preview Flags

Scope: applies to `crates/ruff_python_formatter/src/expression/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rules for expression nodes capable of participating in fluent chains
- Syntax tree formatting modules handling call, attribute access, and subscript expressions

### Rules

- **R-5BC0B124-001** MAY: Expression formatting implementations MAY inspect preview flags such as crate::preview::is_fluent_layout_split_first_call_enabled when calculating layout parameters within crate::expression::CallChainLayout.

### Verify

- Discover the workspace test execution script from the repository manifest and execute formatting suite tests covering expression nodes.
- Discover the static analysis and linting script from the project configuration and execute compliance checks across expression formatting modules.

**Accept when:**

- All expression formatting verification test suites execute successfully with zero regression failures across call, attribute, and subscript expressions.
- Verification checks confirm that all chained expression formatting implementations delegate chain boundary and line-breaking calculations to the centralized layout module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test pipelines validating expression formatting test suites
- Verified by: Peer code review verifying expression formatters conform to the shared chain layout contract
- Violation handling: Pull requests containing expression formatters that implement independent chain layout logic are blocked from merging
- Violation handling: Violations identified during code review require refactoring to delegate layout decisions to the shared layout module
- Exception process: Exceptions require documented architectural review detailing why an expression variant cannot participate in shared chain layout coordination.
- Exception process: Approved exceptions must be tracked with rationale in the repository issue tracking system.
</enforcement>
