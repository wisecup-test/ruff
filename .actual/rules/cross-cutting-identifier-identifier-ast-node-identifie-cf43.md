---
version: 2
name: cross-cutting-identifier-identifier-ast-node-identifie-cf43
description: "Adoption of ruff_python_ast::identifier::Identifier for AST Node Identifier Resolution: Engineers Discover Repository Lock Artifact Verify"
metadata:
  actual:
    adr_id: cf43c805-503c-4781-ad5b-98157db14040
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

# Adoption of ruff_python_ast::identifier::Identifier for AST Node Identifier Resolution: Engineers Discover Repository Lock Artifact Verify

Scope: applies to `crates/ruff_linter/src/checkers/ast/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All rule implementations inspecting syntax tree constructs and emitting diagnostics.
- AST visitor implementations and checkers operating over parsed syntax models.

### Rules

- **R-CF43C805-001** MUST: Engineers MUST discover the repository lock artifact and verify the exact resolved dependency versions before introducing or modifying dependencies.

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
