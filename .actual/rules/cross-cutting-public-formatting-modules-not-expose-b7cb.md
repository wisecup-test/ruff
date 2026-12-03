---
version: 2
name: cross-cutting-public-formatting-modules-not-expose-b7cb
description: "ruff_formatter Public AST Formatting Contracts: Public Formatting Modules Not Expose Internal"
metadata:
  actual:
    adr_id: b7cba5c9-68ef-4381-bbc2-24487593d42d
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

# ruff_formatter Public AST Formatting Contracts: Public Formatting Modules Not Expose Internal

Scope: applies to `crates/ruff_python_formatter/generate.py`, `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Public formatting contracts and structs designed for abstract syntax tree node formatting.
- Formatter rule definitions exposing configuration and layout mechanisms across syntax modules.

### Rules

- **R-B7CBA5C9-001** MUST_NOT: Public formatting modules MUST_NOT expose internal formatting transformation details outside the designated public formatting rule contract structures.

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
