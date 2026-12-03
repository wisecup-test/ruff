---
version: 2
name: cross-cutting-expression-callchainlayout-module-adopti-2672
description: "crate::expression::CallChainLayout Module Adoption for Chained Expression Formatting: Chained Expression Formatting Implementations Subscript Attribute"
metadata:
  actual:
    adr_id: 2672595d-8e04-4d4f-a8b7-e5f1f6a3faca
    status: accepted
    candidate_group_id: 7e27aa91-eb7c-420f-8b63-444a2201a686
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
---

# crate::expression::CallChainLayout Module Adoption for Chained Expression Formatting: Chained Expression Formatting Implementations Subscript Attribute

Scope: applies to `crates/ruff_python_formatter/src/expression/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rules for expression nodes capable of participating in fluent chains
- Syntax tree formatting modules handling call, attribute access, and subscript expressions

### Rules

- **R-2672595D-001** MUST: Chained expression formatting implementations for subscript, attribute, and call expression nodes MUST coordinate multi-node line breaks and indentation through crate::expression::CallChainLayout.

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
