---
version: 2
name: f6afb17b-312e-41e5-89ec-dbbbc873736f-adoption-of-ruff-python-semantic-semanticmodel-for-semantic-analysis-and-symbol-resolution-consumers-inspect-workspace-dependency-7ac9bdc12d0adc2c
description: "Adoption of ruff_python_semantic::SemanticModel for Semantic Analysis and Symbol Resolution: Consumers Inspect Workspace Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: f6afb17b-312e-41e5-89ec-dbbbc873736f
    status: accepted
    candidate_group_id: 2c7c9060-14a1-425f-8565-82325ac1474a
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/fix/**
      - src/rules/**
---

# Adoption of ruff_python_semantic::SemanticModel for Semantic Analysis and Symbol Resolution: Consumers Inspect Workspace Dependency Manifest Authoritative

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/fix/**`
- `src/rules/**`

## Context

- The linter architecture requires consistent, accurate identification of symbol bindings, imported modules, and scope boundaries across diverse rule suites.
- Without a centralized semantic abstraction, individual rule implementations risk duplicating symbol lookup logic, mishandling variable shadowing, and generating false positives.
- Multiple rule categories consistently depend on ruff_python_semantic::SemanticModel to query contextual information while decoupling rule logic from symbol table construction.

## Problem Statement

Lint rules operating directly on abstract syntax trees require semantic awareness of bindings, scopes, and imported names. Re-implementing symbol resolution within individual rule passes introduces divergent resolution logic, increases maintenance overhead, and risks severe performance degradation across multi-rule execution.

## Decision

- **R-F6AFB17B-001** MUST: Consumers MUST inspect the workspace dependency manifest and authoritative resolution lock artifact to verify dependency declarations and ensure exact version alignment before consuming or modifying module APIs.

## Policy Block

In scope:

- Rule implementations and diagnostic helpers within the linter engine requiring contextual, semantic, or binding information.
- Transformations and automated fixes that depend on resolved symbol names and import definitions.

Out of scope:

- Purely syntactic, token-based, or lexical checks that do not require scope, binding, or import resolution.
- Standalone formatting utilities that operate strictly on AST geometry and source text layout.

## Rationale

- Centralizing symbol resolution and scope tracking in ruff_python_semantic::SemanticModel guarantees uniform semantics across all lint rules.
- Decoupling semantic modeling from AST visitor logic allows the semantic model to be computed once per file and queried efficiently by dozens of rules.
- Evidence across rule modules demonstrates widespread convergence on ruff_python_semantic::SemanticModel as the authoritative semantic context provider.

## Consequences

Positive:

- Guarantees unified and accurate symbol resolution across all rule implementations.
- Eliminates duplicate symbol lookup logic and prevents inconsistent handling of variable shadowing.
- Reduces overall linting overhead by sharing the precomputed semantic model across all active rules.

Negative:

- Couples rule implementations to the API contract and internal data structures of ruff_python_semantic::SemanticModel.
- Changes to core semantic representation require coordinated updates across all dependent rule modules.

## Alternatives

- Ad-hoc AST traversal and local symbol tracking within individual rule files (rejected)
  Rejected because: Causes duplicate symbol resolution logic, inconsistent scoping behavior, and redundant computation across rules.
  When valid: Valid only in standalone, isolated syntax checkers with zero external dependency infrastructure.
- Direct AST annotation during the initial parsing phase (rejected)
  Rejected because: Blurs the separation between pure syntax representation and semantic analysis, bloating AST node definitions.
  When valid: Valid in monolithic compiler pipelines where AST and symbol table data structures are permanently unified.

## Risks

- Performance bottlenecks if semantic queries perform unindexed or repetitive traversals on large files.
  Mitigation: Index symbol bindings and scope hierarchies in the semantic model to provide constant-time lookups.
  Owner: Linter Core Architecture Team
- Semantic model API drift breaking rule implementations across modules.
  Mitigation: Maintain strict internal module boundaries, backwards-compatible query methods, and comprehensive regression test suites.
  Owner: Linter Core Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Rule authors should query existing semantic model methods rather than attempting manual identifier matching or scope traversal.
- When adding new semantic queries, extend the semantic model interface or specialized analysis submodules to ensure reusability across rules.

## Continuation Context

Verify commands:

- Discover the primary build and test automation commands from repository configuration and execute the linter test suite.
- Execute repository static analysis and module boundary checks to confirm that rule files access semantic data solely via the designated semantic model interface.

Accept when:

- All unit and integration tests across rule implementations pass without regressions.
- Rule implementations access symbol resolution and scope inspection exclusively through the semantic model interface.
- Automated dependency and lint checks pass with no structural boundary violations.

## Enforcement

- Verified by: Automated continuous integration test suites and static analysis passes.
- Verified by: Architecture and code reviews for all rule additions or modifications.
- Violation handling: Pull requests containing localized symbol tracking or ad-hoc scope traversals will be rejected during automated checks and code review.
- Violation handling: Violations must be refactored to utilize the centralized semantic model APIs before merge.
- Exception process: Exceptions require documented justification demonstrating why the centralized semantic model cannot support the required analysis.
- Exception process: Formal approval must be granted by the core architecture maintainers with an accompanying tracking issue to enhance the semantic model.
