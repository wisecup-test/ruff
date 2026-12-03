---
version: 2
name: cross-cutting-syntax-tree-node-formatting-implementati-94b9
description: "Adoption of ruff_formatter for AST Code Formatting: Syntax Tree Node Formatting Implementations Use"
metadata:
  actual:
    adr_id: 94b932fb-ee74-45b1-9844-d8afb3803cdf
    status: accepted
    candidate_group_id: 304edb2e-6c6f-4b11-81c9-6cbb1bf4d454
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/statement/**
      - src/type_param/**
---

# Adoption of ruff_formatter for AST Code Formatting: Syntax Tree Node Formatting Implementations Use

Scope: applies to `crates/ruff_python_formatter/src/statement/**`, `crates/ruff_python_formatter/src/type_param/**`.

These rules are ALWAYS ACTIVE for:
- All formatting modules responsible for transforming abstract syntax tree nodes into formatted text.

### Rules

- **R-94B932FB-001** MUST: Syntax tree node formatting implementations MUST use ruff_formatter primitives, routing layout operations through ruff_formatter::write and returning ruff_formatter::FormatResult.

### Verify

- Discover the project build and test runner from repository manifests and execute the test suite covering formatter modules.
- Discover the workspace static analysis and verification tasks to confirm all formatting contracts compile cleanly without warnings.

**Accept when:**

- All syntax tree node formatting routines compile and return ruff_formatter::FormatResult without bypassing ruff_formatter::write.
- Automated test suites discovered from the repository pass without formatting regressions or panics.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suite execution verifying syntax tree formatting outputs.
- Verified by: Static analysis and peer review of pull requests touching formatting modules.
- Violation handling: Formatting implementations that bypass ruff_formatter::write or avoid ruff_formatter::FormatResult will be flagged during code review.
- Violation handling: Automated test failures caused by non-compliant formatting output block pull request merges.
- Exception process: Submit an architectural exception request detailing why ruff_formatter primitives cannot accommodate the specific formatting requirement.
- Exception process: Obtain approval from the code formatting domain maintainers before introducing alternative formatting mechanisms.
</enforcement>
