---
version: 2
name: cross-cutting-formatting-implementations-not-bypass-ru-611c
description: "Adoption of ruff_formatter for AST Code Formatting: Formatting Implementations Not Bypass Ruff Formatter"
metadata:
  actual:
    adr_id: 611c885c-e6e3-40d9-9f81-3bc3741c7fcb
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

# Adoption of ruff_formatter for AST Code Formatting: Formatting Implementations Not Bypass Ruff Formatter

Scope: applies to `crates/ruff_python_formatter/src/statement/**`, `crates/ruff_python_formatter/src/type_param/**`.

These rules are ALWAYS ACTIVE for:
- All formatting modules responsible for transforming abstract syntax tree nodes into formatted text.

### Rules

- **R-611C885C-001** MUST_NOT: Formatting implementations MUST_NOT bypass ruff_formatter::write by manually appending to raw string buffers for layout generation.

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
