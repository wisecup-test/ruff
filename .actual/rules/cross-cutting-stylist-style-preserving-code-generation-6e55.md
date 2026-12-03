---
version: 2
name: cross-cutting-stylist-style-preserving-code-generation-6e55
description: "Adoption of ruff_python_codegen::Stylist for Style-Preserving Code Generation: Codemods Renamers Syntax Transformations Pass Borrowed"
metadata:
  actual:
    adr_id: 6e559d4e-a2ab-45a4-8601-8559f46fa21c
    status: accepted
    candidate_group_id: 7730e1da-a721-42f1-8e30-9e627a26359e
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of ruff_python_codegen::Stylist for Style-Preserving Code Generation: Codemods Renamers Syntax Transformations Pass Borrowed

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Lint rule implementations generating diagnostics with automated fixes.
- Checkers evaluating physical line formatting and import organization.
- Source renamers and CST matching routines that emit replacement text.

### Rules

- **R-6E559D4E-001** SHOULD: Codemods, renamers, and syntax transformations SHOULD pass borrowed references to ruff_python_codegen::Stylist throughout helper routines to ensure uniform style preservation across multi-step edits.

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
