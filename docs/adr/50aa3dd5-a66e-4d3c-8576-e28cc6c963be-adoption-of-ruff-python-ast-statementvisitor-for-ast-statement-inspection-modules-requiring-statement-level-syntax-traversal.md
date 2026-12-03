---
version: 2
name: 50aa3dd5-a66e-4d3c-8576-e28cc6c963be-adoption-of-ruff-python-ast-statementvisitor-for-ast-statement-inspection-modules-requiring-statement-level-syntax-traversal
description: "Adoption of ruff_python_ast StatementVisitor for AST Statement Inspection: Modules Requiring Statement Level Syntax Traversal"
metadata:
  actual:
    adr_id: 50aa3dd5-a66e-4d3c-8576-e28cc6c963be
    status: accepted
    candidate_group_id: 64ab30f4-5c9f-4604-94be-e6977510b590
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# Adoption of ruff_python_ast StatementVisitor for AST Statement Inspection: Modules Requiring Statement Level Syntax Traversal

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/**`
- `src/rules/**`

## Context

- Statement-level AST traversal is required across multiple linting rules and semantic analysis checks to inspect syntactic structures and statements.
- Direct recursion and ad-hoc traversal across statement nodes lead to duplicate traversal logic and inconsistent traversal depths across rules.
- The ruff_python_ast module provides a dedicated StatementVisitor trait interface designed to standardize statement traversal across checking and formatting subsystems.

## Problem Statement

Rule implementations and semantic checkers require structured access to statement nodes within syntax trees without replicating traversal routines. Ad-hoc pattern matching and recursive inspection across nested statement hierarchies increase boilerplate, risk omitting nested blocks, and complicate maintenance when AST node definitions evolve.

## Decision

- **R-50AA3DD5-001** MUST: Modules requiring statement-level syntax traversal MUST implement or invoke the ruff_python_ast::statement_visitor::StatementVisitor interface rather than constructing ad-hoc statement recursion loops.

## Policy Block

In scope:

- Rule modules and semantic checkers performing syntax analysis across statement nodes.
- Transformations and AST-level inspections within the linter analysis pipeline.

Out of scope:

- Lexical analysis or token-only lint checks that do not evaluate statement AST nodes.
- Direct expression-only evaluations that do not require statement boundary traversal.

## Rationale

- Six distinct analysis modules demonstrate convergence on StatementVisitor, establishing it as the standard mechanism for statement-level AST iteration.
- Standardizing on a single visitor trait prevents divergence in how nested statement suites and control-flow blocks are traversed across rules.
- Centralizing statement traversal in the AST library isolates rule authors from changes in AST node representations.

## Consequences

Positive:

- Provides uniform statement navigation across all linting rules and AST checking modules.
- Decreases duplicate traversal code and lowers maintenance burden when AST schemas evolve.
- Establishes a clear architectural boundary between AST iteration and rule-specific diagnostic evaluation.

Negative:

- Couples rule checking implementations to the visitor lifecycle and traversal ordering of the AST crate.
- May introduce additional call overhead for rules that only require shallow inspection of top-level statement boundaries.

## Alternatives

- Manual ad-hoc recursive matching over statement collections (rejected)
  Rejected because: Leads to duplicate recursive boilerplate, inconsistent traversal depth, and heightened bug rates across disparate rule modules.
  When valid: Valid only in single-file scripts or isolated one-off utility functions outside the core analysis pipeline.
- Generic whole-tree AST visitor without dedicated statement specialization (rejected)
  Rejected because: Traverses every intermediate expression and leaf token, introducing unnecessary overhead when only statement boundaries require inspection.
  When valid: Valid when linting rules require full syntax tree introspection at expression and token levels simultaneously.

## Risks

- Changes in AST node definitions within the AST module could alter visitor traversal order or break custom visitor implementations.
  Mitigation: Validate visitor traversal behavior against test suites covering comprehensive statement syntax.
  Owner: engineering team
- Overhead from deep visitor recursion on large syntax trees with deeply nested control blocks.
  Mitigation: Apply early exit strategies within visitor callbacks when targeted patterns cannot match the current subtree.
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
- Implement custom visitors by embedding required state within a visitor struct and implementing the statement visitor trait methods corresponding to the target AST constructs.
- Coordinate statement traversal with semantic model state when rules depend on symbol resolution or variable scope bindings alongside syntactic structure.

## Continuation Context

Verify commands:

- Discover the workspace test runner command from the repository build configuration and execute the suite of tests targeting AST visitor rules.
- Discover the repository static analysis and formatting command from project metadata and verify zero compiler or linting warnings across visitor implementations.

Accept when:

- All unit and integration tests for statement visitor implementations pass without errors.
- Static verification and linter checks pass with zero warnings across modules adopting the visitor trait.
- No direct ad-hoc recursion loops over statement collections exist in rule implementations where the visitor trait applies.

## Enforcement

- Verified by: Continuous integration test passes validating rule and checker behaviors.
- Verified by: Peer code review checking adherence to standard visitor patterns for AST traversal.
- Violation handling: Code reviews will reject pull requests introducing ad-hoc statement recursion loops where the visitor trait is applicable.
- Violation handling: Flag and refactor custom statement iteration routines during routine module maintenance.
- Exception process: Exceptions require documented justification demonstrating why the standard visitor trait cannot fulfill specialized traversal needs, approved by maintainers.
