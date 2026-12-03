---
version: 2
name: b31070cd-9427-43d4-b890-2bbe678abc15-adoption-of-ruff-python-ast-helpers-for-python-ast-node-interrogation-developers-discover-repository-dependency-manifest-authoritative
description: "Adoption of ruff_python_ast::helpers for Python AST Node Interrogation: Developers Discover Repository Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: b31070cd-9427-43d4-b890-2bbe678abc15
    status: accepted
    candidate_group_id: e52e144e-a955-4157-ab90-9d6ae92f0f11
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/analyze/**
      - src/rules/**
---

# Adoption of ruff_python_ast::helpers for Python AST Node Interrogation: Developers Discover Repository Dependency Manifest Authoritative

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/ast/analyze/**`
- `src/rules/**`

## Context

- The linting engine analyzes Python abstract syntax trees across numerous distinct rule sets and statement-level inspection passes.
- Direct, uncoordinated tree traversal within individual lint rules risks inconsistent handling of language syntax variants and significant logic duplication.
- Centralizing common AST node queries into dedicated helper modules ensures consistent syntactic interrogation while decoupling rule-specific logic from raw AST representation details.

## Problem Statement

Without a standardized, centralized helper module for abstract syntax tree inspection, individual lint rules and statement checkers tend to implement ad-hoc pattern matching and traversal routines, leading to subtle behavioral discrepancies across rule sets and substantial code duplication.

## Decision

- **R-B31070CD-001** MUST: Developers MUST discover the repository dependency manifest and authoritative lock artifact to verify the exact resolved version of internal and workspace module dependencies before introducing or altering AST helper integrations.

## Policy Block

In scope:

- AST-based lint rule implementations and statement checker passes that inspect or traverse Python syntax tree structures.
- Shared helper modules providing AST querying and syntax tree manipulation utilities.

Out of scope:

- Non-AST lint rules that operate strictly on raw source text or token streams without syntax tree structures.
- External command-line interface utilities that do not perform syntax tree inspection.

Exceptions:

- **EXC-20-001** A lint rule evaluates an idiosyncratic AST node structure that has no structural equivalence or reuse potential across any other rule or checker pass
  Approval: Architecture review approval from the engine core maintainers
  Documentation: Document the rule-specific AST matching rationale and non-reusability justification in module comments

## Rationale

- Centralizing AST interrogation routines in ruff_python_ast::helpers eliminates divergent AST inspection implementations across rule sets and ensures consistent semantic interpretation of Python syntax tree nodes.
- Relying on shared helper routines reduces maintenance overhead and defects when Python language grammar updates introduce new node variants.
- Separating AST inspection helpers from specific rule violation diagnostics facilitates unit testing of syntax tree queries in isolation.

## Consequences

Positive:

- Ensures uniform AST query semantics and edge-case handling across all lint rules and checker passes.
- Eliminates redundant syntax tree traversal and node pattern matching logic across the codebase.
- Enables isolated unit testing of complex AST node queries independently from diagnostic reporting logic.

Negative:

- Couples individual lint rule implementations to the API contract and evolution of the shared AST helper module.
- Requires maintaining backwards compatibility or coordinated refactoring across rule modules when helper function signatures change.

## Alternatives

- Decentralized ad-hoc AST node pattern matching implemented directly within each individual lint rule (rejected)
  Rejected because: Leads to extensive code duplication, divergent handling of Python grammar edge cases, and high maintenance overhead across disparate rule sets
  When valid: When a rule inspects unique, unshared syntax tree variants that have no general applicability across any other checker or rule
- Independent full AST visitor traversals executed per lint rule outside the centralized checker framework (rejected)
  Rejected because: Incurs substantial performance penalties by repeatedly traversing the syntax tree rather than reusing coordinated checker passes and shared query helpers
  When valid: When an analyzer functions as an isolated external utility decoupled from the primary linting execution pipeline

## Risks

- Breaking changes in shared AST helper signatures impacting multiple lint rules simultaneously
  Mitigation: Maintain comprehensive unit test coverage for helper functions and execute continuous integration verification on all dependent rule modules.
  Owner: engineering team
- Over-generalization of helper functions leading to sub-optimal AST inspection paths for performance-critical rules
  Mitigation: Profile checker passes during benchmark suites and optimize helper functions for fast execution paths on common node variants.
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
- When developing new lint rules, inspect the shared AST helper module to identify existing query functions for target syntax nodes before creating bespoke matching routines.
- Validate AST helper functions using isolated unit test harnesses with parsed expression fixtures to verify behavior across syntax edge cases.

## Continuation Context

Verify commands:

- Discover the workspace test execution script in the repository configuration and run unit tests for the AST helper and rule analyzer modules.
- Inspect the continuous integration configuration for static analysis and lint checks, and run the designated check command to verify compliance.

Accept when:

- All unit tests exercising AST node interrogation and lint rule evaluation pass successfully without regression.
- Static analysis checks confirm that syntax tree inspection conforms to established AST helper patterns without duplicate traversal implementations.

## Enforcement

- Verified by: Automated continuous integration test suite executions exercising AST helpers and rule analyzers across syntax variations.
- Verified by: Peer review during code changes ensuring new AST queries utilize shared helper utilities instead of introducing local ad-hoc traversals.
- Violation handling: Pull requests introducing duplicate AST inspection logic where shared helpers exist will be blocked pending refactoring into helper routines.
- Violation handling: Discovered ad-hoc AST pattern matching will be scheduled for consolidation into the shared helper module.
- Exception process: Submit an architectural review request to the engine maintainers detailing the unique AST inspection requirement and justifying why shared helper integration is unfeasible.
