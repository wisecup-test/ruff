---
version: 2
name: cross-cutting-crate-comments-sourcecomment-formatters-330f
description: "Internal Module Adoption: crate::comments::SourceComment: Formatters Handling Multi Branch Control Flow"
metadata:
  actual:
    adr_id: 330f5bcc-abb8-47d7-8a58-d2b6d586b8b1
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

# Internal Module Adoption: crate::comments::SourceComment: Formatters Handling Multi Branch Control Flow

Scope: applies to `crates/ruff_python_formatter/src/comments/**`, `crates/ruff_python_formatter/src/statement/**`.

These rules are ALWAYS ACTIVE for:
- All AST statement formatters and dedicated comment formatting submodules in the formatting engine.

### Rules

- **R-330F5BCC-001** MUST: Formatters handling multi-branch control flow structures MUST query comment helpers within the crate::comments module, including leading_alternate_branch_comments, to position comments relative to branch clauses.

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
