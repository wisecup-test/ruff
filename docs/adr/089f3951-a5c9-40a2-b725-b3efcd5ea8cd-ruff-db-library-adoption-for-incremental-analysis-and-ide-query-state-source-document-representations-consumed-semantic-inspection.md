---
version: 2
name: 089f3951-a5c9-40a2-b725-b3efcd5ea8cd-ruff-db-library-adoption-for-incremental-analysis-and-ide-query-state-source-document-representations-consumed-semantic-inspection
description: "ruff_db Library Adoption for Incremental Analysis and IDE Query State: Source Document Representations Consumed Semantic Inspection"
metadata:
  actual:
    adr_id: 089f3951-a5c9-40a2-b725-b3efcd5ea8cd
    status: accepted
    candidate_group_id: 49c0079c-eeba-46ee-81b3-5739d1c8a709
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# ruff_db Library Adoption for Incremental Analysis and IDE Query State: Source Document Representations Consumed Semantic Inspection

Date: 2026-03-03
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language server capabilities including call hierarchy, type hierarchy, workspace symbol lookup, and inline hints require access to parsed syntax trees and file metadata.
- Uncoordinated filesystem reads and isolated parsing across disparate feature modules lead to performance degradation and inconsistent semantic coordinates.
- Adopting ruff_db provides a centralized query-based framework that manages file identity, tracks source changes, and exposes memoized syntax trees.

## Problem Statement

Implementing language intelligence queries across independent IDE service modules without a shared incremental database results in fragmented file representations, duplicate parsing passes, and inconsistent diagnostic coordinates. A standardized library and module contract is required to coordinate file state, parse trees, and cross-file references across all semantic features.

## Decision

- **R-089F3951-001** MUST: All source document representations consumed by semantic inspection routines MUST be typed as ruff_db::files::File handles to maintain uniform identity across query boundaries.

## Policy Block

In scope:

- All language intelligence query functions, semantic navigation handlers, and symbol search routines within the IDE services crate.
- Diagnostic annotation builders and source span mapping utilities that reference project files.

Out of scope:

- External transport protocol serialization adapters that do not interact with semantic syntax trees.
- Standalone command-line configuration parsers operating outside the compiler query database.

Exceptions:

- **EXC-20-001** Isolated syntax transformation utilities that operate on raw source text without accessing project context or cross-file state.
  Approval: Architecture Review Board
  Documentation: Document exception rationale in module design specifications.

## Rationale

- Centralizing file tracking through ruff_db::files::File guarantees stable file identities across all query boundaries and diagnostic spans.
- Routing syntax tree access through ruff_db::parsed::parsed_module prevents redundant parsing of identical source inputs across disparate IDE features.
- Abstracting query execution over the Db trait enables deterministic unit testing with in-memory cursor fixtures and isolated snapshot verification.

## Consequences

Positive:

- Ensures uniform file identity and source position tracking across all semantic queries and diagnostic reporting.
- Eliminates duplicate parsing by memoizing parsed syntax tree representations through centralized database queries.
- Facilitates deterministic and isolated testing of complex language features using mock database instances and cursor fixtures.

Negative:

- Increases architectural dependency on internal database query interfaces and schema representations across all IDE services.
- Requires developers to structure feature logic around query traits rather than imperative direct invocations.
- Demands disciplined cache management to maintain acceptable memory bounds in prolonged language server sessions.

## Alternatives

- Direct filesystem access and ad-hoc AST parsing in individual query handlers (rejected)
  Rejected because: Bypasses query memoization, causes redundant parsing passes across features, and complicates multi-file consistency during interactive sessions.
  When valid: Single-shot command-line utilities operating on isolated files without interactive responsiveness requirements.
- Global shared mutable syntax tree cache (rejected)
  Rejected because: Impairs thread safety, introduces race conditions during concurrent analysis, and prevents deterministic test isolation.
  When valid: Single-threaded batch analyzers processing immutable source snapshots in a single pass.

## Risks

- Tight coupling between IDE service modules and the internal database storage abstractions.
  Mitigation: Encapsulate database access behind narrow trait interfaces such as Db to limit exposure of storage internals.
  Owner: Engineering Team
- Memory consumption scaling with accumulated file versions in long-running query sessions.
  Mitigation: Configure appropriate query garbage collection policies and cache eviction boundaries within the database runtime.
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
- Feature implementations should consume database state via trait boundaries rather than concrete structs to maintain test substitutability.
- Source file identifiers must be passed as ruff_db::files::File handles to ensure source span resolution maps to authoritative database representations.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution command from the root repository configuration and execute the test suite for language feature crates.
- Inspect repository automation manifests to identify and execute the static analysis and type verification checks across the IDE query modules.

Accept when:

- All unit and snapshot test suites for language intelligence queries pass without regression.
- Static type analysis and database trait compliance checks complete with zero errors.

## Enforcement

- Verified by: Continuous integration pipelines executing unit and snapshot test suites across all language query modules.
- Verified by: Peer code reviews validating compliance with database trait usage and query signatures.
- Violation handling: Pull requests that bypass database abstractions or introduce direct filesystem access in query modules are blocked from merging until refactored.
- Exception process: Exceptions require documented architectural review and formal approval in the project issue tracker before implementation.
