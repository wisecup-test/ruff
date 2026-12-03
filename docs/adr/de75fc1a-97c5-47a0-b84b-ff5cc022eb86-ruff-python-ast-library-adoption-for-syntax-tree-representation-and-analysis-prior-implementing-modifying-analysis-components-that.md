---
version: 2
name: de75fc1a-97c5-47a0-b84b-ff5cc022eb86-ruff-python-ast-library-adoption-for-syntax-tree-representation-and-analysis-prior-implementing-modifying-analysis-components-that
description: "ruff_python_ast Library Adoption for Syntax Tree Representation and Analysis: Prior Implementing Modifying Analysis Components That"
metadata:
  actual:
    adr_id: de75fc1a-97c5-47a0-b84b-ff5cc022eb86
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

# ruff_python_ast Library Adoption for Syntax Tree Representation and Analysis: Prior Implementing Modifying Analysis Components That

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/ast/analyze/**`
- `src/rules/**`

## Context

- The static analysis engine evaluates lint rules across diverse syntax constructs of the target language.
- To maintain modularity and avoid tight coupling between syntax parsing and lint rule execution, the system delegates syntax tree representation to a dedicated module, ruff_python_ast.
- Analysis handlers receive strongly typed syntax structures from ruff_python_ast and interact with checker context to emit diagnostic violations.

## Problem Statement

Without a standardized syntax tree model, analysis modules risk developing disparate or duplicate representations of language grammar constructs, leading to inconsistent traversal logic, increased maintenance overhead, and tighter coupling between parser implementation details and lint inspection rules.

## Decision

- **R-DE75FC1A-001** MUST: Prior to implementing or modifying analysis components that consume versioned library interfaces, developers MUST inspect the repository lock artifact to determine the exact resolved dependency version and confirm API availability.

## Policy Block

In scope:

- All syntax analysis handlers and inspection passes that evaluate language constructs.
- Lint rule implementations operating on abstract syntax tree nodes.

Out of scope:

- Lexical analysis passes that operate exclusively on raw token streams without building syntax structures.
- Line-based or text-based checks that inspect raw source formatting without grammar comprehension.

## Rationale

- Centralizing syntax tree definitions in ruff_python_ast decouples grammar modeling from rule checking, allowing independent evolution and optimization of parser structures.
- Strongly typed node definitions provide compiler-enforced safety across dozens of specialized analysis modules, reducing runtime errors during syntax traversal.
- A shared syntax representation ensures consistent visitor navigation and uniform diagnostic reporting across diverse linting rules.

## Consequences

Positive:

- Provides a unified, type-safe data model for all grammar constructs across the linting engine.
- Decouples parser maintenance and grammar updates from rule-specific inspection logic.
- Improves maintainability by standardizing how syntax traversal handlers interact with checker context.

Negative:

- Changes to syntax node definitions in the underlying library require coordinated updates across dependent analysis handlers.
- Requires analysis developers to familiarize themselves with the specialized node hierarchy and accessor methods of the adopted library.

## Alternatives

- In-line parser representations and ad-hoc syntax node definitions within each analysis module (rejected)
  Rejected because: Causes fragmentation of grammar modeling, increases duplicate parsing overhead, and prevents uniform diagnostic generation across rules.
  When valid: Isolated single-purpose scripts that perform basic pattern matching without a comprehensive rule suite.
- Dynamic untyped syntax dictionaries or generic object graphs for syntax traversal (rejected)
  Rejected because: Eliminates compile-time structural guarantees, increases the risk of traversal crashes on unexpected syntax variants, and degrades performance.
  When valid: Rapid prototyping of dynamic inspection routines in dynamically typed runtime environments.

## Risks

- Upstream changes to syntax node structures could break downstream analysis handlers across multiple rules.
  Mitigation: Enforce strict lock-file resolution and automated regression test coverage across all analysis modules prior to adopting updated node schemas.
  Owner: Static Analysis Engineering Team
- Performance degradation if analysis handlers perform redundant node traversal without checking rule activation status.
  Mitigation: Enforce early rule enablement filtering through the checker context before traversing child syntax structures.
  Owner: Performance and Core Engine Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Analysis handlers should be organized modularly, with each handler focusing on a distinct syntactic category and delegating rule verification to specialized checker methods.
- When inspecting complex syntax trees, combine syntax node traversal with semantic scope models rather than maintaining duplicate scope tracking inside individual rule handlers.

## Continuation Context

Verify commands:

- Discover the workspace verification task defined in the project build configuration and execute the test suite covering syntax analysis modules.
- Locate the repository lint and static analysis scripts and run them across all checker components to verify rule conformity.

Accept when:

- All unit and regression test suites for syntax analysis handlers pass without diagnostic errors.
- Repository static checks confirm complete adherence to typed syntax node models with zero unhandled node variants.

## Enforcement

- Verified by: Continuous integration test passes triggered on all code contributions.
- Verified by: Peer review gating on pull requests modifying syntax analysis handlers.
- Violation handling: Code submissions introducing non-standard syntax node types or omitting rule enablement gates are rejected during automated validation or review.
- Violation handling: Identified violations must be refactored to align with standard syntax tree interfaces and checker context patterns.
- Exception process: Any requirement for unrepresented syntax nodes must be proposed as an extension to the syntax library and approved through architectural review.
