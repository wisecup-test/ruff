---
version: 2
name: cross-cutting-analysis-handlers-integrate-companion-se-2cfe
description: "ruff_python_ast Library Adoption for Syntax Tree Representation and Analysis: Analysis Handlers Integrate Companion Semantic Indexing"
metadata:
  actual:
    adr_id: 2cfeec63-d838-4f36-be7c-4806d9e4c958
    status: accepted
    candidate_group_id: 17c9f5db-a81c-486d-af53-0c10e3329cdd
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/analyze/**
      - src/rules/**
---

# ruff_python_ast Library Adoption for Syntax Tree Representation and Analysis: Analysis Handlers Integrate Companion Semantic Indexing

Scope: applies to `crates/ruff_linter/src/checkers/ast/analyze/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All syntax analysis handlers and inspection passes that evaluate language constructs.
- Lint rule implementations operating on abstract syntax tree nodes.

### Rules

- **R-2CFEEC63-001** MAY: Analysis handlers MAY integrate companion semantic indexing and text range utilities alongside ruff_python_ast nodes when syntactic inspection requires scope or source coordinate qualification.

### Verify

- Discover the workspace verification task defined in the project build configuration and execute the test suite covering syntax analysis modules.
- Locate the repository lint and static analysis scripts and run them across all checker components to verify rule conformity.

**Accept when:**

- All unit and regression test suites for syntax analysis handlers pass without diagnostic errors.
- Repository static checks confirm complete adherence to typed syntax node models with zero unhandled node variants.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test passes triggered on all code contributions.
- Verified by: Peer review gating on pull requests modifying syntax analysis handlers.
- Violation handling: Code submissions introducing non-standard syntax node types or omitting rule enablement gates are rejected during automated validation or review.
- Violation handling: Identified violations must be refactored to align with standard syntax tree interfaces and checker context patterns.
- Exception process: Any requirement for unrepresented syntax nodes must be proposed as an extension to the syntax library and approved through architectural review.
</enforcement>
