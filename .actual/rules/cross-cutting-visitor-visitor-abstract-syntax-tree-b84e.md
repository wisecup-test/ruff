---
version: 2
name: cross-cutting-visitor-visitor-abstract-syntax-tree-b84e
description: "Adoption of ruff_python_ast::visitor::Visitor for Abstract Syntax Tree Traversal: Rule Implementations Override Specific Node Visit"
metadata:
  actual:
    adr_id: b84e76a9-9cac-47e3-9d9e-a3204470b1f6
    status: accepted
    candidate_group_id: 1675c4d6-2444-46be-af7d-92ab4ea40182
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_python_ast::visitor::Visitor for Abstract Syntax Tree Traversal: Rule Implementations Override Specific Node Visit

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of lint rules and syntactic analysis modules requiring traversal of abstract syntax tree subtrees

### Rules

- **R-B84E76A9-001** MAY: Rule implementations MAY override specific node visit methods on `ruff_python_ast::visitor::Visitor` to short-circuit subtree exploration when descendant nodes are irrelevant to the violation criteria.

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
