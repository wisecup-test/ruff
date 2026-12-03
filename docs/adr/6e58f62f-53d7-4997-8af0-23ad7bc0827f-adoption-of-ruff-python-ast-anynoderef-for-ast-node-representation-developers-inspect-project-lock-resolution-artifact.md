---
version: 2
name: 6e58f62f-53d7-4997-8af0-23ad7bc0827f-adoption-of-ruff-python-ast-anynoderef-for-ast-node-representation-developers-inspect-project-lock-resolution-artifact
description: "Adoption of ruff_python_ast::AnyNodeRef for AST Node Representation: Developers Inspect Project Lock Resolution Artifact"
metadata:
  actual:
    adr_id: 6e58f62f-53d7-4997-8af0-23ad7bc0827f
    status: accepted
    candidate_group_id: ec30f9ba-ec66-4e7a-9ada-b08bcb416e6e
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/fix/**
      - src/rules/flake8_simplify/rules/**
---

# Adoption of ruff_python_ast::AnyNodeRef for AST Node Representation: Developers Inspect Project Lock Resolution Artifact

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/fix/**`
- `src/rules/flake8_simplify/rules/**`

## Context

- Rule implementations and diagnostic fix utilities require frequent access to syntax tree nodes of varying types to determine code spans and structural relationships.
- Syntactic node representations risk memory overhead and API fragmentation when disparate node categories require distinct visitor pathways or heap allocations.
- Analysis routines and edit builders must query source positions and child relationships uniformly without constructing owned copies of AST nodes.
- Multiple rule definitions and automated fix routines consistently import and reference ruff_python_ast::AnyNodeRef to operate over heterogeneous syntax elements.

## Problem Statement

Inspecting diverse abstract syntax tree nodes across diagnostic rules and automated code edits creates architectural duplication and performance overhead if every node type requires dedicated traversal logic or heap-allocated polymorphism. The linter and fix infrastructure requires a unified, non-allocating reference type to query syntactic nodes uniformly while preserving precise node identity and range boundaries.

## Decision

- **R-6E58F62F-001** MUST: Developers MUST inspect the project lock and resolution artifact to verify the exact resolved version of ruff_python_ast and related workspace modules before introducing or altering AST node reference logic.

## Policy Block

In scope:

- Syntax tree traversal and node inspection within linting rules and semantic validation routines
- Diagnostic edit builders and code fix generation utilities querying node ranges

Out of scope:

- Low-level parser tokenization routines operating strictly on raw byte or character streams prior to AST construction
- Independent workspace crates with no syntax tree dependencies

Exceptions:

- **EXC-20-001** A rule requires deep mutation or construction of synthesized syntax tree nodes that cannot be represented as borrowed references
  Approval: Architecture Review Board
  Documentation: Document rationale and benchmark results in the module documentation

## Rationale

- Evidence across diagnostic rules and fix builders demonstrates widespread reliance on ruff_python_ast::AnyNodeRef to standardize syntactic node handling.
- Using a borrowed reference abstraction eliminates unnecessary allocations during high-frequency syntax traversal and rule matching.
- Centralizing node access patterns through a unified reference interface simplifies maintenance across multiple linting rules and ensures consistent range extraction.

## Consequences

Positive:

- Provides a consistent and zero-cost mechanism for traversing and querying heterogeneous AST nodes across rules.
- Reduces memory allocations during rule execution by enforcing borrowed reference semantics.
- Decouples rule implementations from internal AST node enum memory layouts.

Negative:

- Requires pattern matching or downcasting when specific node properties are required by specialized rules.
- Lifetimes are bound to the underlying syntax tree, constraining the persistence of node references beyond rule inspection passes.

## Alternatives

- Dynamic trait objects for AST node inspection (rejected)
  Rejected because: Trait objects introduce virtual dispatch overhead and heap allocation requirements incompatible with high-throughput linting requirements.
  When valid: Valid in plugin-oriented architectures where external third-party crates define arbitrary AST node types at runtime.
- Monolithic concrete AST enum passing across all rules (rejected)
  Rejected because: Directly passing massive top-level enums couples all rule functions to top-level syntax definitions and complicates generic range extraction.
  When valid: Valid in simple compilers with a small, fixed set of node variants.

## Risks

- Lifetime propagation across complex rule helper functions may increase signature verbosity.
  Mitigation: Encapsulate traversal and lookup helpers within context objects that manage borrowed AST references.
  Owner: engineering team
- Breaking changes in upstream AST node variant definitions could invalidate existing downcasting patterns.
  Mitigation: Rely on pattern matching with exhaustive handling and centralized accessor methods.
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
- Construct rule checkers to receive borrowed node references rather than taking owned AST structures.
- Utilize provided range query methods on borrowed nodes to generate precise source locations for diagnostic emissions and automated fixes.

## Continuation Context

Verify commands:

- Discover and execute the repository test suite to verify that rule implementations using AST node references pass all unit and regression test suites.
- Discover and execute the static analysis and type checking verification scripts configured in the project manifest to ensure clean compilation without lifetime or type errors.

Accept when:

- All unit tests and integration tests for rule checks and fix generators pass with zero failures.
- Static verification scripts complete successfully with zero type or lifetime errors.

## Enforcement

- Verified by: Continuous integration pipelines executing repository test suites and static analysis checks on every pull request.
- Verified by: Peer code review confirming that rule implementations conform to borrowed node reference guidelines.
- Violation handling: Pull requests introducing owned node clones or bypassing the reference abstraction are rejected during review.
- Violation handling: Automated build checks fail on lifetime or type mismatches.
- Exception process: Submit an architectural exception request detailing why borrowed node references cannot fulfill the operational requirements, subject to tech lead sign-off.
