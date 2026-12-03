---
version: 2
name: cross-cutting-syntax-node-formatting-implementations-a-8ced
description: "ruff_formatter Core Library Adoption: Syntax Node Formatting Implementations Adopt Ruff"
metadata:
  actual:
    adr_id: 8ced1d4e-80d6-4090-ba77-bd24bcb64621
    status: accepted
    candidate_group_id: def3b91a-2be9-463d-89f3-aeccb0c0104b
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/expression/**
      - src/statement/**
---

# ruff_formatter Core Library Adoption: Syntax Node Formatting Implementations Adopt Ruff

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rule implementations for language grammar constructs such as expressions and statement suites.
- Formatting subsystem components integrating with the unified formatting engine pipeline.

### Rules

- **R-8CED1D4E-001** MUST: All syntax node formatting implementations MUST adopt the ruff_formatter library as their underlying formatting engine and implement formatting abstractions using FormatRuleWithOptions for configurable node formatting.

### Verify

- Discover the workspace build and test execution script from the repository manifest and run the test suite covering the formatting components.
- Execute the workspace linting and type verification scripts discovered from project metadata to validate trait implementations.

**Accept when:**

- All unit tests verifying expression and statement suite formatting pass without assertion failures.
- Compiler and lint checks confirm that all formatting rules implement the required formatting interfaces with exact type signatures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines executing compiler checks and formatting test suites.
- Verified by: Peer review verifying compliance with formatting trait boundaries and options propagation conventions.
- Violation handling: Pull requests bypassing formatting library abstractions or implementing manual string formatting are blocked from merging.
- Violation handling: Existing violations discovered during audit must be refactored into standard formatting rules prior to subsequent releases.
- Exception process: Exceptions require formal justification submitted via an architectural exception issue and approval from formatting subsystem maintainers.
</enforcement>
