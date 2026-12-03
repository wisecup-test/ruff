---
version: 2
name: af20ef19-babb-4b72-a92c-1e73f68603fd-public-query-contract-boundaries-for-database-driven-language-services-language-intelligence-endpoints-return-optional-empty
description: "Public Query Contract Boundaries for Database-Driven Language Services: Language Intelligence Endpoints Return Optional Empty"
metadata:
  actual:
    adr_id: af20ef19-babb-4b72-a92c-1e73f68603fd
    status: accepted
    candidate_group_id: e5a3fba1-2ef3-4e95-8500-afae435aadd6
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Public Query Contract Boundaries for Database-Driven Language Services: Language Intelligence Endpoints Return Optional Empty

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language intelligence services such as reference resolution, call hierarchy inspection, symbol search, code actions, and refactorings must serve external consumers and protocol servers.
- Compilers and semantic analysis pipelines undergo frequent internal AST optimizations and data structure revisions that should not break consumer integrations.
- Incremental recomputation demands that language queries execute purely against cached, immutable database snapshots rather than mutable stateful objects.

## Problem Statement

Exposing language analysis capabilities directly through internal compiler representations or mutable stateful service singletons couples external consumers to volatile AST implementations and defeats incremental recomputation. An architectural contract is required to deliver stateless, cacheable language intelligence operations over an immutable query database while presenting stable transfer models to consumers.

## Decision

- **R-AF20EF19-001** SHOULD: Language intelligence endpoints SHOULD return optional or empty collection structures when symbols cannot be resolved rather than panicking or surfacing compiler diagnostics directly.

## Policy Block

In scope:

- All public API modules delivering language server features, code intelligence, symbol search, code actions, and refactoring queries.
- All consumer-facing query endpoints intended for integration with editor protocols or testing harnesses.

Out of scope:

- Internal AST traversal passes, intermediate lowering stages, and private semantic solver subroutines operating entirely within a single crate subsystem.

## Rationale

- Observing twenty-seven language feature modules reveals consistent adherence to public query functions taking database references and source coordinates.
- Stateless query boundaries preserve incremental execution guarantees provided by the database query runtime.
- Returning normalized transfer models protects consumers from internal AST refactoring and enables snapshot-based verification.

## Consequences

Positive:

- Guarantees incremental query recomputation and caching through the shared database abstraction.
- Decouples protocol adapters and test harnesses from internal compiler abstract syntax trees.
- Enables deterministic, reproducible testing using cursor-marked source text and snapshot fixtures.
- Supports concurrent query processing without mutex contention on language service singletons.

Negative:

- Requires explicit mapping and serialization logic between internal semantic entities and public transfer structures.
- Increases the number of intermediate data structures that must be maintained across protocol updates.
- Positional coordinate lookups require robust offset-to-node indexing infrastructure across the database.

## Alternatives

- Stateful Service Objects Holding Compiled AST In-Memory (rejected)
  Rejected because: Impedes incremental cache invalidation, prevents concurrent query parallelization, and introduces cache synchronization bugs across file modifications.
  When valid: Single-file monolithic script analyzers with no incremental reactivity requirements.
- Direct Public Exposure of Compiler Semantic AST Nodes (rejected)
  Rejected because: Tightly couples language server protocols and external consumers to internal compiler AST representation, making refactoring impossible without breaking public contracts.
  When valid: Internal compiler compiler-pass pipelines where AST transformations occur within private package boundaries.

## Risks

- Performance overhead resulting from translating deep semantic graph objects into public value structures.
  Mitigation: Employ zero-copy string references and small-collection optimizations in public transfer structures.
  Owner: Engineering Team
- Contract drift between protocol client expectations and public query signature evolution.
  Mitigation: Define semantic versioning policies on public contract modules and deprecate legacy transfer types gracefully.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Design all new language intelligence capabilities as functional query operations accepting a database reference and source position coordinates.
- Define transfer data structures with derived equality, debug, and cloning traits to simplify consumption and snapshot testing.
- Use cursor-based harness abstractions for integration tests to ensure tests remain decoupled from specific editor transport protocols.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the language service integration test suite.
- Discover and run the repository public API contract verification checks.

Accept when:

- All language service endpoints expose stateless public functions taking database context and position coordinates.
- Query responses return protocol-agnostic transfer structures without exposing internal AST or semantic tree nodes.
- Automated test suites verify cursor-driven query contracts against snapshot fixtures across multi-file scenarios.

## Enforcement

- Verified by: Automated continuous integration checks validating public module export signatures.
- Verified by: Cursor-driven snapshot test suites exercising query contracts across diverse language structures.
- Verified by: Architecture linting preventing internal compiler types from leaking into public interface return types.
- Violation handling: Pull requests exposing mutable state, internal AST references, or bypassing database context parameters will be rejected by CI.
- Violation handling: Violations must be remediated to conform to the functional database query contract before branch merge.
- Exception process: Proposed contract exceptions must be submitted via an architecture review request detailing why database-backed query encapsulation is technically infeasible.
- Exception process: Exceptions require formal written sign-off from the language platform maintainers before merging.
