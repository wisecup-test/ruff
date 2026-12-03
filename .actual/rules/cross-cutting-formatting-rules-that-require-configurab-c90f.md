---
version: 2
name: cross-cutting-formatting-rules-that-require-configurab-c90f
description: "ruff_formatter Public AST Formatting Contracts: Formatting Rules That Require Configurable Parameters"
metadata:
  actual:
    adr_id: c90f7e27-e918-4ba6-bb97-fc428d82e968
    status: accepted
    candidate_group_id: b8158507-baaa-4c6e-9c92-6b9a854420f0
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - generate.py
      - src/**
---

# ruff_formatter Public AST Formatting Contracts: Formatting Rules That Require Configurable Parameters

Scope: applies to `crates/ruff_python_formatter/generate.py`, `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Public formatting contracts and structs designed for abstract syntax tree node formatting.
- Formatter rule definitions exposing configuration and layout mechanisms across syntax modules.

### Rules

- **R-C90F7E27-001** MUST: Formatting rules that require configurable parameters MUST implement FormatRuleWithOptions to expose explicit formatting configuration contracts.

### Verify

- derive_build_tool_from_manifest && execute_project_test_suite
- derive_linter_from_manifest && execute_public_api_verification

**Accept when:**

- All public formatting contracts compile and conform to the standardized formatter contract interfaces without public API breakage.
- Project test and contract validation suites pass cleanly across all formatting modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated public API linting and symbol visibility analysis in continuous integration pipelines.
- Verified by: Compiler type checking enforcing trait implementation signatures for formatting contracts.
- Violation handling: Pull requests introducing unapproved public formatting signatures or bypassing standardized traits fail CI verification.
- Violation handling: Non-conforming implementations must be refactored to implement the approved formatting contract structures.
- Exception process: Submit an architectural variance request outlining why a syntax node cannot adhere to standard formatting contracts.
- Exception process: Obtain formal review and approval from architectural code owners prior to merging non-conforming contracts.
</enforcement>
