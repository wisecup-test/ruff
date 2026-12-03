---
version: 2
name: cross-cutting-comments-ast-comment-placement-associati-6466
description: "Adoption of crate::comments for AST Comment Placement and Association: Before Implementing Updating Any Module Interacting"
metadata:
  actual:
    adr_id: 64668464-622c-4026-b943-856a84b04fcb
    status: accepted
    candidate_group_id: 61d781ae-5c42-4504-9a0d-1a05f6402b84
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
---

# Adoption of crate::comments for AST Comment Placement and Association: Before Implementing Updating Any Module Interacting

Scope: applies to `crates/ruff_python_formatter/src/comments/**`.

These rules are ALWAYS ACTIVE for:
- Formatting pipelines where source comments and syntactic trivia must be preserved across parsing and formatting passes.
- AST visitor implementations that inspect syntax node spans to associate adjacent or dangling comments.

### Rules

- **R-64668464-001** MUST: Before implementing or updating any module interacting with external dependencies, the engineering team MUST discover the dependency manifest and authoritative resolution lock artifact in the repository to verify exact dependency versions and public API compatibility.

### Verify

- Discover the workspace build and test execution configuration from repository manifests and execute unit tests targeting the comment placement subsystem.
- Discover and run snapshot test validation commands to ensure comment association outputs match accepted snapshots.

**Accept when:**

- All comment association unit tests and debug snapshot assertions pass with zero failures.
- Source code formatting preserves comments across all syntactic constructs without comment loss or syntax invalidation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing comment unit tests and snapshot validations.
- Verified by: Pull request architectural reviews ensuring all comment interactions route through crate::comments rather than modifying node structures.
- Violation handling: Pull requests attempting to embed comment metadata into syntax tree node types or bypassing place_comment will be blocked during review and continuous integration.
- Exception process: Exceptions require approval from formatting subsystem maintainers accompanied by an architectural proposal documenting why external comment association cannot support the specific formatting requirement.
</enforcement>
