---
version: 2
name: 63b617d0-8235-4fef-b257-9bb4d2c26215-standardization-on-ruff-db-files-file-as-core-document-representation-in-language-server-request-handlers-language-server-request-30fe0ad52f72fd9b
description: "Standardization on ruff_db::files::File as Core Document Representation in Language Server Request Handlers: Language Server Request Handlers Operating Source"
metadata:
  actual:
    adr_id: 63b617d0-8235-4fef-b257-9bb4d2c26215
    status: accepted
    candidate_group_id: bb3de0a2-0d07-4799-90fe-90f614b5da8a
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# Standardization on ruff_db::files::File as Core Document Representation in Language Server Request Handlers: Language Server Request Handlers Operating Source

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/**`

## Context

- Language server request handlers must access document contents, calculate line and column positions, and resolve syntax representations across disparate language server protocol capabilities.
- Direct disk I/O or independent document buffer caching across individual request handlers creates state divergence and undermines incremental analysis.
- The ruff_db::files::File abstraction encapsulates document identification and storage within the incremental project database.
- Standardizing file identity around ruff_db::files::File coordinates request handling with database query snapshots.

## Problem Statement

Language server endpoints handling features such as type hierarchy queries, inlay hints, code actions, and document symbols require a unified, cache-coherent representation of source files. Operating directly on raw filesystem paths or uncoordinated string buffers risks consistency hazards, redundant parsing, and cache invalidation failures across concurrent requests.

## Decision

- **R-63B617D0-001** MUST: All language server request handlers operating on source files MUST accept or resolve documents as ruff_db::files::File instances through the active project database snapshot.

## Policy Block

In scope:

- Language server API request handlers interacting with source documents.
- Subsystems querying or transforming file-level syntax, diagnostics, and semantic structures.

Out of scope:

- Non-file language server notifications and workspace-level configuration requests that do not target source text.
- Low-level database persistence layers where raw byte streams are initially ingested.

## Rationale

- Evidence demonstrates uniform consumption of ruff_db::files::File across document symbol, inlay hint, code action, and type hierarchy handlers.
- Anchoring operations to ruff_db::files::File guarantees that queries leverage Salsa-backed incremental memoization without re-reading source assets from disk.
- Centralizing on a single file handle type unifies offset mapping and diagnostic range translation across disparate language server protocol endpoints.

## Consequences

Positive:

- Guarantees cache consistency and snapshot isolation across concurrent language server queries.
- Eliminates duplicated text loading, offset calculations, and file decoding logic across request endpoints.
- Enables incremental computation and invalidation tracking across the project database.

Negative:

- Couples server request handlers directly to the internal database abstraction layer.
- Requires request handlers to resolve snapshots before accessing document text.

## Alternatives

- Direct Filesystem and Buffer Access in Request Handlers (rejected)
  Rejected because: Bypassing the database file abstraction causes cache inconsistency and prevents incremental invalidation across request handlers.
  When valid: Valid only in standalone command-line utilities that do not run within an incremental compilation or language server daemon.
- Generic Source File Abstraction Trait (rejected)
  Rejected because: Adds unnecessary indirection and interface overhead when the project standardizes on a single incremental database engine.
  When valid: Valid in multi-engine architectures supporting heterogeneous compiler backends.

## Risks

- Changes to internal database file representations could break request handler signatures.
  Mitigation: Encapsulate file queries behind stable database accessor methods and verify through integration test suites.
  Owner: Language Server Engineering Team
- Stale snapshot references could lead to serving outdated responses if request lifecycles decouple from database transactions.
  Mitigation: Enforce scoped snapshot lifecycles tied to incoming request handling contexts.
  Owner: Language Server Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Resolve document references through the active snapshot session before executing query logic within request handlers.
- Maintain position transformations and offset calculations using text abstractions provided by the core database ecosystem.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting verification suite to confirm request handlers adhere to type and boundary constraints.
- Discover and run the test harness covering language server request endpoints to validate document query behavior.

Accept when:

- All language server API handlers compile and pass test suites while referencing ruff_db::files::File.
- No request handlers introduce uncoordinated file I/O or raw text buffers.

## Enforcement

- Verified by: Continuous integration test passes and compilation checks.
- Verified by: Peer code review on language server request handler pull requests.
- Violation handling: Pull requests containing direct file I/O or alternate file handles in request handlers will be blocked until refactored.
- Exception process: Exceptions require documented architecture review and approval by the language server leads.
