---
version: 2
name: c7e958a4-7eb1-4203-a347-857080cb2468-adoption-of-ruff-db-for-query-based-document-and-syntax-modeling-in-ide-services-ide-feature-implementations-syntax-analysis-routines
description: "Adoption of ruff_db for Query-Based Document and Syntax Modeling in IDE Services: Ide Feature Implementations Syntax Analysis Routines"
metadata:
  actual:
    adr_id: c7e958a4-7eb1-4203-a347-857080cb2468
    status: accepted
    candidate_group_id: 17202bfd-d929-46a9-ae81-45ccbefa8050
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db for Query-Based Document and Syntax Modeling in IDE Services: Ide Feature Implementations Syntax Analysis Routines

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language service features such as inlay hints, folding ranges, and auto-import generation require access to parsed syntax trees and text buffers.
- Independent parsing passes and unstructured file reading introduce latency and state inconsistency in interactive environments.
- The codebase employs an incremental query database pattern to provide memoized access to compilation units and source files.

## Problem Statement

Interactive IDE features require high-performance, synchronized access to syntax trees and file contents across multiple inspection passes. Uncoordinated file reading and detached parsing cause redundant work and state fragmentation. A unified database-driven abstraction is required to provide incremental, memoized access to document representations.

## Decision

- **R-C7E958A4-001** MUST: All IDE feature implementations and syntax analysis routines MUST access source text and parsed syntax trees exclusively through ruff_db database queries rather than performing direct filesystem reads or independent parsing passes.

## Policy Block

In scope:

- Implementation of IDE capabilities including folding ranges, inlay hints, code actions, and auto-imports.
- Syntax tree analysis and source position inspections within language server feature crates.

Out of scope:

- Standalone helper utilities operating strictly on detached raw string buffers without workspace context.
- External protocol serialization boundaries converting internal analysis models to client payloads.

## Rationale

- The query database architecture decouples language service inspection passes from physical storage details.
- Memoizing parsed syntax trees and text slices through query functions prevents duplicate computational overhead across overlapping IDE requests.
- Adopting shared document abstractions ensures consistency between the core compiler engine and IDE tooling layers.

## Consequences

Positive:

- Guarantees memoized AST parsing and uniform source text indexing across IDE operations.
- Eliminates redundant disk reads by centralizing document snapshots within the query engine.
- Ensures deterministic testing through simulated database fixtures and cursor abstractions.

Negative:

- Tight coupling between IDE feature code and internal database query abstractions.
- Requires understanding of query-based memoization patterns for all contributors implementing language service features.

## Alternatives

- Direct filesystem access and standalone AST parsing per request (rejected)
  Rejected because: Causes redundant disk I/O, repeated parsing passes, and state desynchronization across concurrent IDE analysis features.
  When valid: In isolated single-file CLI utilities that do not require incremental computation or shared state.
- Ad-hoc in-memory cache detached from the shared database engine (rejected)
  Rejected because: Introduces duplicate cache invalidation logic and fragments source document synchronization across compiler and IDE layers.
  When valid: When integrating third-party external tools unable to link against the internal database engine.

## Risks

- Internal query changes in the database crate could require cascading updates across all IDE feature modules.
  Mitigation: Expose clean query-driven public functional APIs in feature modules to shield consumers from internal database storage mechanics.
  Owner: engineering team
- Long-lived query database handles could retain outdated file versions during rapid user edits.
  Mitigation: Ensure query database handles and snapshots are transiently scoped to request lifecycles.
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
- IDE feature queries should accept generic or trait-bounded database references to support testing with lightweight mock contexts.
- Snapshot tests should verify both diagnostic structures and source text ranges produced by database-driven features.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution directive from repository configuration artifacts and execute unit and integration test suites.
- Execute discovered repository static analysis checks to verify module dependency boundaries and query usage compliance.

Accept when:

- All IDE capability test suites pass, demonstrating deterministic retrieval of parsed modules and source text through database abstractions.
- No unauthorized filesystem reads or standalone parsing invocations exist within the language service modules.

## Enforcement

- Verified by: Automated continuous integration checks executing workspace test suites and snapshot assertions.
- Verified by: Static import analysis verifying that IDE modules depend on database query interfaces rather than direct file I/O utilities.
- Violation handling: Pull requests introducing direct disk reads or independent parser invocations in IDE crates will be blocked in code review and CI.
- Violation handling: Violating modules must be refactored to consume database query handles.
- Exception process: Submit an architectural review request detailing why an analysis routine cannot operate within the query database context.
- Exception process: Require sign-off from compiler and IDE infrastructure maintainers before introducing bypasses.
