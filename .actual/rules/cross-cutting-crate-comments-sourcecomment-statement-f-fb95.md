---
version: 2
name: cross-cutting-crate-comments-sourcecomment-statement-f-fb95
description: "Internal Module Adoption: crate::comments::SourceComment: Statement Formatters Comment Formatting Subroutines Model"
metadata:
  actual:
    adr_id: fb952f2f-f18a-44ce-8272-748b710e7981
    status: accepted
    candidate_group_id: 4662d6d5-19ca-4c03-9935-b74cdda04fbe
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
      - src/statement/**
---

# Internal Module Adoption: crate::comments::SourceComment: Statement Formatters Comment Formatting Subroutines Model

Scope: applies to `crates/ruff_python_formatter/src/comments/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- All AST statement formatters and dedicated comment formatting submodules in the formatting engine.

### Rules

- **R-FB952F2F-001** MUST: Statement formatters and comment formatting subroutines MUST model and process source code comment trivia through the crate::comments::SourceComment abstraction rather than raw token manipulation or unparsed string slices.

### Verify

- Discover the workspace test runner from the repository manifest and execute the automated test suite targeting statement and comment formatting.
- Discover the repository static analysis and formatting verification scripts to confirm conformity with comment handling rules.

**Accept when:**

- All automated regression tests for syntax statement and comment formatting pass without failure.
- Source comment positioning remains deterministic across statement and branch boundaries without losing trivia ranges.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated integration test suites verifying comment retention and formatting idempotency.
- Verified by: Peer review during formatter rule contributions to ensure direct token manipulation is not introduced in statement formatting routines.
- Violation handling: Pull requests that bypass the shared comment abstraction or format comments as raw text will be blocked by review and required to refactor.
- Exception process: Exceptions require architectural review and must demonstrate that the syntax construct cannot represent its trivia through the shared comment model.
</enforcement>
