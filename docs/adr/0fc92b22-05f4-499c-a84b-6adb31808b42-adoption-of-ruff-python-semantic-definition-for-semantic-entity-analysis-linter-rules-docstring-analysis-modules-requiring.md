---
version: 2
name: 0fc92b22-05f4-499c-a84b-6adb31808b42-adoption-of-ruff-python-semantic-definition-for-semantic-entity-analysis-linter-rules-docstring-analysis-modules-requiring
description: "Adoption of ruff_python_semantic::Definition for Semantic Entity Analysis: Linter Rules Docstring Analysis Modules Requiring"
metadata:
  actual:
    adr_id: 0fc92b22-05f4-499c-a84b-6adb31808b42
    status: accepted
    candidate_group_id: 1401a4d6-3cfc-42ca-978a-228e05121494
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/docstrings/**
      - src/rules/**
---

# Adoption of ruff_python_semantic::Definition for Semantic Entity Analysis: Linter Rules Docstring Analysis Modules Requiring

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/docstrings/**`
- `src/rules/**`

## Context

- Lint rules and docstring validators require reliable identification of Python symbol definitions, including functions, classes, and parameter scopes.
- Analyzing syntactic AST structures independently across distinct lint rules introduces divergent scope models and redundant symbol resolution passes.
- The codebase uses ruff_python_semantic to represent semantic entities and make scope resolution accessible to lint rules and docstring parsers.

## Problem Statement

Evaluating Python definitions, annotations, and docstrings across independent linting rules without a unified semantic abstraction leads to duplicate scope parsing, inconsistent visibility calculations, and brittle rule-specific AST traversals.

## Decision

- **R-0FC92B22-001** MUST: Linter rules and docstring analysis modules requiring semantic entity resolution MUST query semantic context through ruff_python_semantic::Definition rather than implementing ad-hoc scope resolution.

## Policy Block

In scope:

- Linter rule implementations that evaluate Python definitions, symbol visibility, annotations, or docstrings.
- Docstring parsing, sectioning, and summary validation modules within the linting engine.

Out of scope:

- Purely lexical or token-level lint rules that operate independently of AST semantics or symbol definitions.
- Low-level syntax parser definitions that precede semantic graph construction.

## Rationale

- Static analysis shows consistent adoption of ruff_python_semantic::Definition across docstring parsing and rule implementations.
- Consolidating semantic entity representations under ruff_python_semantic guarantees consistent visibility, parameter boundaries, and docstring bindings across independent checks.
- A shared definition abstraction allows AST visitors to query semantic state without running redundant symbol-table resolution routines.

## Consequences

Positive:

- Standardizes access to symbol context, visibility, and parameter definitions across diverse linting rule sets.
- Eliminates redundant scope-resolution logic across syntactic visitors and docstring parsing routines.
- Enables shared docstring extraction and validation logic to anchor on uniform definition boundaries.

Negative:

- Linter rules and docstring analyzers maintain an explicit compile-time dependency on the semantic module and its data structures.
- Breaking schema changes to semantic definition representations require coordinated refactoring across all consuming rule modules.

## Alternatives

- Direct AST node inspection and manual parent-pointer traversal for symbol definition resolution (rejected)
  Rejected because: Manual traversal duplicates scope and binding logic across dozens of lint rules and leads to semantic inconsistencies.
  When valid: When writing lightweight syntactic checks that do not depend on enclosing scope or visibility semantics.
- Decentralized rule-specific definition structures created per lint category (rejected)
  Rejected because: Creates fragmented data models that prevent sharing analysis helpers and docstring bindings across rules.
  When valid: When isolating experimental rule categories with unstable domain abstractions.

## Risks

- Modifications to definition internal representations could propagate breaking changes to numerous lint rules.
  Mitigation: Encapsulate internal definition state behind stable accessor methods and preserve semantic interface stability across releases.
  Owner: engineering team
- Overly complex semantic resolution within definition methods could introduce performance regressions during rule execution.
  Mitigation: Ensure definition queries avoid heavy recomputations and rely on pre-indexed semantic tables built during semantic analysis passes.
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
- Rules consuming Python definitions should access associated AST nodes and line range metrics through definition accessors rather than manual offset calculations.
- Docstring extractors should bind directly to semantic definition references to ensure consistent section parsing across rule domains.

## Continuation Context

Verify commands:

- Discover and execute the project workspace compilation command to verify interface compatibility across all modules consuming semantic definitions.
- Discover and run the project test suite for rules and docstring modules to verify semantic resolution behavior.

Accept when:

- All rule implementations and docstring inspection modules compile without direct scope re-implementations and resolve semantic context through ruff_python_semantic::Definition.
- Static analysis passes without unmanaged AST scope inspection in modules governed by semantic definition policies.

## Enforcement

- Verified by: Automated continuous integration checks that validate module dependency boundaries and compile-time interface conformance.
- Verified by: Peer review on all changes modifying semantic queries or introducing new lint rules.
- Violation handling: Pull requests introducing local re-implementations of definition semantics or bypassing ruff_python_semantic::Definition will be blocked by automated review gates.
- Violation handling: Identified violations must be refactored to consume the shared semantic definition interface.
- Exception process: Developers must submit an architecture exception request with benchmark data demonstrating why standard semantic model resolution cannot satisfy performance or isolation constraints.
- Exception process: Exceptions require sign-off from the static analysis architecture maintainers prior to merging.
