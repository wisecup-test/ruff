---
version: 2
name: cross-cutting-stylist-style-preserving-code-generation-f0e5
description: "Adoption of ruff_python_codegen::Stylist for Style-Preserving Code Generation: Rule Implementations Not Invent Independent Whitespace"
metadata:
  actual:
    adr_id: f0e5db1c-86c2-4b61-97af-5d6dc2f78648
    status: accepted
    candidate_group_id: 7730e1da-a721-42f1-8e30-9e627a26359e
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of ruff_python_codegen::Stylist for Style-Preserving Code Generation: Rule Implementations Not Invent Independent Whitespace

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Lint rule implementations generating diagnostics with automated fixes.
- Checkers evaluating physical line formatting and import organization.
- Source renamers and CST matching routines that emit replacement text.

### Rules

- **R-F0E5DB1C-001** MUST_NOT: Rule implementations MUST NOT invent independent whitespace indentation, quote selection, or newline serialization logic outside of ruff_python_codegen::Stylist interfaces.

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
