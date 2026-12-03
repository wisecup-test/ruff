---
version: 2
name: cross-cutting-identifier-identifier-ast-node-identifie-8d66
description: "Adoption of ruff_python_ast::identifier::Identifier for AST Node Identifier Resolution: Rule Implementations Not Perform Custom String"
metadata:
  actual:
    adr_id: 8d66f089-c1f1-487d-8613-d8fe326e11a1
    status: accepted
    candidate_group_id: 8ebca6b6-f39f-410b-b786-8227e347f91e
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/**
      - src/rules/**
---

# Adoption of ruff_python_ast::identifier::Identifier for AST Node Identifier Resolution: Rule Implementations Not Perform Custom String

Scope: applies to `crates/ruff_linter/src/checkers/ast/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All rule implementations inspecting syntax tree constructs and emitting diagnostics.
- AST visitor implementations and checkers operating over parsed syntax models.

### Rules

- **R-8D66F089-001** MUST_NOT: Rule implementations MUST NOT perform custom string slicing or manual byte offset calculations to identify syntax node names when ruff_python_ast::identifier::Identifier provides the source location.

### Verify

- Discover the workspace build and test invocation directives from the repository configuration and execute the unit and integration test suite.
- Discover the linting and static analysis commands declared in the project workspace manifest and run them to verify rule compliance.

**Accept when:**

- All workspace unit and integration test suites pass without regressions.
- Static analysis and architectural conformance checks complete with zero errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and static analysis passes.
- Verified by: Mandatory peer code reviews for all rule additions and modifications.
- Violation handling: Automated check failure blocking pull request merge on non-conforming AST access patterns.
- Violation handling: Rejection in code review for rule implementations using manual token offset calculations.
- Exception process: Submit an architectural review request with technical rationale when a syntax construct cannot be resolved through ruff_python_ast::identifier::Identifier.
</enforcement>
