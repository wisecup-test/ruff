---
version: 2
name: cross-cutting-visitor-visitor-abstract-syntax-tree-03bc
description: "Adoption of ruff_python_ast::visitor::Visitor for Abstract Syntax Tree Traversal: Rule Implementations Utilize Existing Specialized Domain"
metadata:
  actual:
    adr_id: 03bce148-c6aa-4dac-9eee-9528d8739730
    status: accepted
    candidate_group_id: 1675c4d6-2444-46be-af7d-92ab4ea40182
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# Adoption of ruff_python_ast::visitor::Visitor for Abstract Syntax Tree Traversal: Rule Implementations Utilize Existing Specialized Domain

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of lint rules and syntactic analysis modules requiring traversal of abstract syntax tree subtrees

### Rules

- **R-03BCE148-001** SHOULD: Rule implementations SHOULD utilize existing specialized domain visitors such as `ruff_python_ast::helpers::ReturnStatementVisitor` when inspecting standard sub-structures rather than constructing bespoke full-tree visitor implementations.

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
