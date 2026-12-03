---
version: 2
name: cross-cutting-visitor-visitor-abstract-syntax-tree-497f
description: "Adoption of ruff_python_ast::visitor::Visitor for Abstract Syntax Tree Traversal: Lint Rules Not Implement Hoc Recursive"
metadata:
  actual:
    adr_id: 497f553f-428c-43b9-a345-adc213de5a90
    status: accepted
    candidate_group_id: 1675c4d6-2444-46be-af7d-92ab4ea40182
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_python_ast::visitor::Visitor for Abstract Syntax Tree Traversal: Lint Rules Not Implement Hoc Recursive

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of lint rules and syntactic analysis modules requiring traversal of abstract syntax tree subtrees

### Rules

- **R-497F553F-001** MUST_NOT: Lint rules MUST NOT implement ad-hoc recursive matching functions over syntax tree node variants when an existing `ruff_python_ast::visitor::Visitor` implementation or visitor hook can traverse the target subtree.

### Verify

- Discover the workspace verification runner from the repository root and execute the test suite covering rule implementations.
- Discover and run the project static analysis and linting checks to ensure compliant AST visitor implementations across all rule modules.

**Accept when:**

- All rule unit and integration tests executing visitor-based AST analysis pass without errors or regressions.
- Static verification confirms that rule implementations inspect nested syntax trees via the visitor interface without unhandled AST node variants.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites validating syntax rule diagnostic outcomes across test suites.
- Verified by: Peer code review checking adherence to visitor patterns for AST traversal in rule modules.
- Violation handling: Rule implementations that introduce manual recursive AST navigation loops are blocked during review and directed to implement the standard visitor interface.
- Exception process: Exceptions require approval from compiler and linter maintainers with documented performance or architectural justification for custom traversal logic.
</enforcement>
