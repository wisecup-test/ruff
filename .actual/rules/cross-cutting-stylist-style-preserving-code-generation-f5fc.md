---
version: 2
name: cross-cutting-stylist-style-preserving-code-generation-f5fc
description: "Adoption of ruff_python_codegen::Stylist for Style-Preserving Code Generation: Code Generation Import Reorganization Automated Replacement"
metadata:
  actual:
    adr_id: f5fcbab1-4adb-4e00-a6fe-5087ec059b0d
    status: accepted
    candidate_group_id: 7730e1da-a721-42f1-8e30-9e627a26359e
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of ruff_python_codegen::Stylist for Style-Preserving Code Generation: Code Generation Import Reorganization Automated Replacement

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Lint rule implementations generating diagnostics with automated fixes.
- Checkers evaluating physical line formatting and import organization.
- Source renamers and CST matching routines that emit replacement text.

### Rules

- **R-F5FCBAB1-001** MUST: All code generation, import reorganization, and automated replacement routines MUST use ruff_python_codegen::Stylist to derive and apply file-level formatting conventions rather than hardcoding whitespace or quote characters.

### Verify

- Discover and execute the repository compilation and test runner scripts to ensure all rule implementations referencing ruff_python_codegen::Stylist compile and pass unit tests.
- Run repository static analysis and lint verification scripts across all rule implementations and checkers to confirm compliance with module import and code generation standards.

**Accept when:**

- All unit and integration tests for linter rules, codemods, and checkers pass without style generation regressions.
- Automated fix generation suites produce replacement text adhering to surrounding indentation and quotation conventions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying fix generation snapshots and rule diagnostics.
- Verified by: Peer code review for all new rule implementations and checkers modifying source text.
- Violation handling: Pull requests introducing manual whitespace or quote heuristics outside ruff_python_codegen::Stylist will be blocked in review.
- Exception process: Exceptions for specialized syntax rules requiring non-standard formatting must be reviewed and approved by the tooling maintainers.
</enforcement>
