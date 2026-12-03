---
version: 2
name: 4c85d52d-87aa-451b-ae9b-e9ad429360ec-adoption-of-ruff-db-as-core-incremental-database-and-virtual-filesystem-for-ide-services-ide-language-service-queries-access-source
description: "Adoption of ruff_db as Core Incremental Database and Virtual Filesystem for IDE Services: Ide Language Service Queries Access Source"
metadata:
  actual:
    adr_id: 4c85d52d-87aa-451b-ae9b-e9ad429360ec
    status: accepted
    candidate_group_id: 41e6aeea-6df2-4f60-9bf6-9528963e4c5f
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db as Core Incremental Database and Virtual Filesystem for IDE Services: Ide Language Service Queries Access Source

Date: 2026-02-28
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language server protocol features require low-latency access to source text, parsed syntax trees, and semantic models across multiple interrelated files.
- Performing repeated file reads and re-parsing syntax trees on every editor keystroke causes severe performance degradation and high memory churn.
- A centralized virtual filesystem and query database layer is required to cache intermediate syntax representations and coordinate incremental invalidations across language services.

## Problem Statement

Interactive language services demand sub-millisecond query responses across complex multi-file projects, but disparate filesystem access and uncoordinated parsing introduce high latency, duplicate in-memory abstract syntax trees, and inconsistent diagnostic output. A unified virtual filesystem and query database layer is necessary to coordinate source ingestion, parsing memoization, and diagnostic emission across all language features.

## Decision

- **R-4C85D52D-001** MUST: All IDE language service queries MUST access source documents, parsed syntax trees, and file metadata exclusively through ruff_db database queries rather than operating directly on the physical filesystem or raw file paths.

## Policy Block

In scope:

- All IDE language service queries including references, call hierarchy, renaming, symbol lookups, folding ranges, and semantic tokens.
- Language service feature modules consuming syntax trees, file contents, and diagnostic reporting.

Out of scope:

- Standalone entry points that configure and initialize the top-level database instance.
- External protocol transport serialization layers converting internal diagnostic records to transport-level payloads.

## Rationale

- Adopting ruff_db as the central database abstraction ensures all IDE queries share memoized parsed modules, preventing redundant parsing overhead during interactive sessions.
- Standardizing on ruff_db::files::File provides a consistent virtual file handle across all features, eliminating divergent path representations.
- Unifying diagnostic emission through ruff_db::diagnostic structures enables consistent reporting and automated regression snapshot testing across all language server handlers.

## Consequences

Positive:

- Guarantees incremental query computation and memoization across all code intelligence handlers.
- Maintains a single source of truth for virtual file identities, source text, and parsed syntax trees.
- Standardizes diagnostic structures across all IDE capabilities, enabling uniform snapshot testing and protocol reporting.

Negative:

- Introduces strong architectural coupling across all IDE service modules to the internal query database design.
- Requires threading a valid database handle through all code intelligence query APIs.
- Requires careful query boundary design to prevent coarse-grained invalidations when files change.

## Alternatives

- Direct Filesystem I/O and Independent AST Caches (rejected)
  Rejected because: Reading files directly from disk and managing independent syntax tree caches causes cache divergence, duplicate parsing overhead, and latency spikes in interactive editor environments.
  When valid: Only viable in standalone single-file batch utilities where incremental query memoization is unnecessary.
- Stateless Document Abstraction Interfaces (rejected)
  Rejected because: Abstracting source documents behind stateless trait interfaces without an integrated query engine fails to provide automatic dependency tracking and cache invalidation across interdependent IDE queries.
  When valid: Viable for isolated formatting or linting passes that operate on static file snapshots without cross-file dependencies.

## Risks

- Coarse query dependencies causing premature cache invalidation and excessive recalculation on minor source edits.
  Mitigation: Design IDE queries to depend on fine-grained intermediate sub-queries rather than whole-module definitions to minimize invalidation scope.
  Owner: Language Tooling Team
- Memory growth from retaining parsed syntax trees and source caches across extensive projects.
  Mitigation: Configure database retention policies and evict stale parsed module query results using database lifecycle hooks.
  Owner: Platform Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure all public IDE service functions accept a database reference conforming to the core project database trait.
- Construct diagnostic annotations and spans using the virtual file identifier combined with text ranges derived from parsed abstract syntax tree nodes.

## Continuation Context

Verify commands:

- Discover and run the project test runner to execute unit and snapshot tests across the IDE feature test suites.
- Execute the repository verification workflow to validate database query signatures and static invariants.

Accept when:

- All language intelligence query tests and diagnostic snapshot assertions pass without regressions.
- No IDE feature implementation introduces direct physical filesystem reads or maintains private source text caches.
- All document identifiers and parsed syntax tree lookups resolve strictly via ruff_db database queries.

## Enforcement

- Verified by: Continuous integration automated test suites validating IDE query behavior and snapshot outputs.
- Verified by: Architectural lint checks verifying that IDE service modules do not import physical filesystem I/O modules.
- Verified by: Mandatory peer code review on all new language service features and refactoring pull requests.
- Violation handling: Pull requests that bypass the virtual filesystem or introduce unmemoized file parsing will fail review and be blocked from merging until refactored to use ruff_db.
- Exception process: Architectural exceptions allowing alternative source access patterns require formal architectural review and explicit approval from the core compiler and language tooling leads.
