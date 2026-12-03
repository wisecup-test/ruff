---
version: 2
name: 03bce148-c6aa-4dac-9eee-9528d8739730-adoption-of-ruff-python-ast-visitor-visitor-for-abstract-syntax-tree-traversal-rule-implementations-utilize-existing-specialized-domain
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/rules/**`

## Context

- Rule implementations across the linter codebase frequently require deep inspection of syntax constructs, nested expressions, and statement blocks to identify code patterns and violations.
- Ad-hoc recursive traversal loops over syntax node variants introduce maintenance overhead and risk omitting newly introduced node kinds across grammar revisions.
- The core syntax library exposes `ruff_python_ast::visitor::Visitor` as a standardized mechanism for walking syntax trees and observing specific node variants.

## Problem Statement

Analyzing nested syntax trees across dozens of distinct lint rules without a standardized traversal interface leads to duplicated recursive tree-walking logic, inconsistent handling of child nodes, and fragility when abstract syntax tree definitions evolve.

## Decision

- **R-03BCE148-001** SHOULD: Rule implementations SHOULD utilize existing specialized domain visitors such as `ruff_python_ast::helpers::ReturnStatementVisitor` when inspecting standard sub-structures rather than constructing bespoke full-tree visitor implementations.

## Policy Block

In scope:

- Implementation of lint rules and syntactic analysis modules requiring traversal of abstract syntax tree subtrees

Out of scope:

- Direct single-token inspections or top-level statement checks that do not require recursive descent through child syntax nodes

## Rationale

- Adopting `ruff_python_ast::visitor::Visitor` establishes a uniform pattern for AST inspection across rule modules, centralizing recursive dispatch in the syntax library.
- Specialized visitors such as `ruff_python_ast::helpers::ReturnStatementVisitor` allow reuse of common traversal semantics across disparate rules, reducing duplicate inspection logic.
- Enforcing a standard visitor pattern isolates AST structural navigation from rule diagnostic generation, simplifying rule testing and maintenance.

## Consequences

Positive:

- Standardizes AST node inspection across rule implementation modules through a unified traversal interface.
- Isolates recursive tree navigation from rule diagnostic generation, improving maintainability.
- Enables reuse of specialized domain visitors across distinct rule implementations.

Negative:

- Requires defining dedicated visitor structs and tracking mutable traversal state for multi-node rules.
- Introduces performance overhead if traversal exit conditions and subtree pruning are not explicitly implemented.

## Alternatives

- Manual recursive pattern matching over syntax node variants within individual rule functions (rejected)
  Rejected because: Causes extensive boilerplate duplication and high maintenance burden when abstract syntax tree node definitions evolve.
  When valid: Shallow single-level pattern matching where descendant nodes are never inspected.
- Generic tree folding and functional reduction combinators without visitor traits (rejected)
  Rejected because: Increases cognitive complexity and complicates stateful violation collection across deeply nested statements.
  When valid: Simple functional aggregation of syntax node counts or metrics.

## Risks

- Performance degradation from deeply nested or redundant AST visitor traversals on large source modules.
  Mitigation: Prune traversal early when nested scope boundaries or irrelevant branches are encountered.
  Owner: engineering team
- Visitor API breaking changes across syntax tree library updates.
  Mitigation: Verify visitor method signatures against the locked dependency version and enforce test suites across all rule modules.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Engineers implementing syntax tree visitors should define dedicated state-holding structures implementing `ruff_python_ast::visitor::Visitor`, recording matches and violations in local fields during traversal.
- Traversal depth should be pruned early within visitor implementations when encountering nested scope boundaries that delineate separate semantic contexts.

## Continuation Context

Verify commands:

- Discover the workspace verification runner from the repository root and execute the test suite covering rule implementations.
- Discover and run the project static analysis and linting checks to ensure compliant AST visitor implementations across all rule modules.

Accept when:

- All rule unit and integration tests executing visitor-based AST analysis pass without errors or regressions.
- Static verification confirms that rule implementations inspect nested syntax trees via the visitor interface without unhandled AST node variants.

## Enforcement

- Verified by: Automated test suites validating syntax rule diagnostic outcomes across test suites.
- Verified by: Peer code review checking adherence to visitor patterns for AST traversal in rule modules.
- Violation handling: Rule implementations that introduce manual recursive AST navigation loops are blocked during review and directed to implement the standard visitor interface.
- Exception process: Exceptions require approval from compiler and linter maintainers with documented performance or architectural justification for custom traversal logic.
