---
version: 2
name: cross-cutting-visitor-visitor-abstract-syntax-tree-ccfc
description: "Adoption of ruff_python_ast::visitor::Visitor for Abstract Syntax Tree Traversal: When Integrating Syntax Tree Library Engineers"
metadata:
  actual:
    adr_id: ccfc000b-4e1a-48aa-9b23-f7b955bf5d8f
    status: accepted
    candidate_group_id: 1675c4d6-2444-46be-af7d-92ab4ea40182
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_python_ast::visitor::Visitor for Abstract Syntax Tree Traversal: When Integrating Syntax Tree Library Engineers

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of lint rules and syntactic analysis modules requiring traversal of abstract syntax tree subtrees

### Rules

- **R-CCFC000B-001** MUST: When integrating with the syntax tree library, engineers MUST locate the project dependency manifest and resolve the exact locked version from the repository lock artifact prior to invoking AST visitor APIs.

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
