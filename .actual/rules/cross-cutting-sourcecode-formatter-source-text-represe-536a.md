---
version: 2
name: cross-cutting-sourcecode-formatter-source-text-represe-536a
description: "Adoption of ruff_formatter::SourceCode for Formatter Source Text Representation: Modules Handling Comment Association Ast Trivia"
metadata:
  actual:
    adr_id: 536a20c4-b0ba-4671-a2d3-eba3e4af6b9e
    status: accepted
    candidate_group_id: 70aba197-38aa-4842-943b-e002d3e2cf43
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_formatter::SourceCode for Formatter Source Text Representation: Modules Handling Comment Association Ast Trivia

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules responsible for syntax tree formatting, comment collection, and comment debugging.
- Entrypoint interfaces executing format and debug printing operations.

### Rules

- **R-536A20C4-001** MUST_NOT: Modules handling comment association, AST trivia correlation, or debug formatting MUST NOT access or slice raw source string buffers directly using primitive string slicing where ruff_formatter::SourceCode is available.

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
