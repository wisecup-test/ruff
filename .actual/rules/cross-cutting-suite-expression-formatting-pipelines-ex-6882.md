---
version: 2
name: cross-cutting-suite-expression-formatting-pipelines-ex-6882
description: "ruff_formatter Core Library Adoption: Suite Expression Formatting Pipelines Execute Output"
metadata:
  actual:
    adr_id: 6882b330-01bf-4387-b0e5-2deb14947900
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

# ruff_formatter Core Library Adoption: Suite Expression Formatting Pipelines Execute Output

Scope: applies to `crates/ruff_python_formatter/src/expression/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- Formatting rule implementations for language grammar constructs such as expressions and statement suites.
- Formatting subsystem components integrating with the unified formatting engine pipeline.

### Rules

- **R-6882B330-001** SHOULD: Suite and expression formatting pipelines SHOULD execute output generation through the format! entrypoint using structured formatting contexts.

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
