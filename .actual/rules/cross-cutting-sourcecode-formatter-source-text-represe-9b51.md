---
version: 2
name: cross-cutting-sourcecode-formatter-source-text-represe-9b51
description: "Adoption of ruff_formatter::SourceCode for Formatter Source Text Representation: Utility Functions Operating Exclusively Standalone Token"
metadata:
  actual:
    adr_id: 9b512616-88c3-4e04-8e4c-8df03200be6d
    status: accepted
    candidate_group_id: 70aba197-38aa-4842-943b-e002d3e2cf43
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_formatter::SourceCode for Formatter Source Text Representation: Utility Functions Operating Exclusively Standalone Token

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules responsible for syntax tree formatting, comment collection, and comment debugging.
- Entrypoint interfaces executing format and debug printing operations.

### Rules

- **R-9B512616-001** MAY: Utility functions operating exclusively on standalone token spans without reference to parent source context MAY accept primitive range types rather than full source container references.

### Verify

- discover_project_test_runner && execute_test_suite
- discover_project_linter && execute_linter

**Accept when:**

- All unit and snapshot tests exercising comment formatting and SourceCode slicing execute cleanly without errors.
- Static analysis confirms all comment handling and CLI formatting components use ruff_formatter::SourceCode for source text operations without raw index slicing.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated build and test suites executing comment mapping and formatting tests in continuous integration.
- Verified by: Peer code review checking that new formatting passes adhere to standard source abstraction APIs.
- Violation handling: Code reviews must block patches introducing raw string index slicing in comment or formatting pipelines.
- Violation handling: Violations flagged during automated checks must be refactored to consume ruff_formatter::SourceCode prior to merge.
- Exception process: Submit an architectural exception request detailing why the component cannot consume ruff_formatter::SourceCode.
- Exception process: Obtain sign-off from module maintainers before introducing alternative string container types.
</enforcement>
