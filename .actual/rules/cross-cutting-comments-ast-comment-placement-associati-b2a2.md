---
version: 2
name: cross-cutting-comments-ast-comment-placement-associati-b2a2
description: "Adoption of crate::comments for AST Comment Placement and Association: System Decouple Comment Handling Abstract Syntax"
metadata:
  actual:
    adr_id: b2a2d6b3-c7b2-471a-8f9c-b43893738850
    status: accepted
    candidate_group_id: 61d781ae-5c42-4504-9a0d-1a05f6402b84
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
---

# Adoption of crate::comments for AST Comment Placement and Association: System Decouple Comment Handling Abstract Syntax

Scope: applies to `crates/ruff_python_formatter/src/comments/**`.

These rules are ALWAYS ACTIVE for:
- Formatting pipelines where source comments and syntactic trivia must be preserved across parsing and formatting passes.
- AST visitor implementations that inspect syntax node spans to associate adjacent or dangling comments.

### Rules

- **R-B2A2D6B3-001** MUST: The system MUST decouple comment handling from Abstract Syntax Tree node schemas by implementing comment association through the crate::comments module, utilizing Comments::from_ast and visitor::collect_comments to associate source trivia with syntax nodes without modifying syntax node definitions.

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
