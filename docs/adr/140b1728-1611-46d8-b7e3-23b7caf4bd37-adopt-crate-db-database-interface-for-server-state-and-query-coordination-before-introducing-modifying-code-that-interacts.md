---
version: 2
name: 140b1728-1611-46d8-b7e3-23b7caf4bd37-adopt-crate-db-database-interface-for-server-state-and-query-coordination-before-introducing-modifying-code-that-interacts
description: "Adopt crate::Db Database Interface for Server State and Query Coordination: Before Introducing Modifying Code That Interacts"
metadata:
  actual:
    adr_id: 140b1728-1611-46d8-b7e3-23b7caf4bd37
    status: accepted
    candidate_group_id: 65f32983-229b-4afe-94ab-52319d60d29e
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/server/api/**
---

# Adopt crate::Db Database Interface for Server State and Query Coordination: Before Introducing Modifying Code That Interacts

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/document/**`
- `src/server/api/**`

## Context

- Language server request handling and document range resolution require coordinated access to compiler state, project definitions, and file metadata.
- Direct dependency on concrete database structs across server request endpoints and document mapping layers creates tight coupling and inhibits incremental query caching.
- The codebase establishes crate::Db as the central trait interface unifying project database queries, file range conversions, and symbol resolution.

## Problem Statement

Language server components such as document range translation and symbol request handlers must access underlying compiler database state without coupling to concrete database implementations or fragmenting query execution across independent subsystem caches.

## Decision

- **R-140B1728-001** MUST: Before introducing or modifying code that interacts with versioned external protocol or database dependencies, developers MUST discover the dependency manifest and authoritative resolution lock artifact to verify the exact resolved version and validate API availability against documentation for that version.

## Policy Block

In scope:

- Server request handling endpoints that query workspace or project state.
- Document and range translation routines converting between protocol representations and internal file positions.

Out of scope:

- Pure formatting utilities and static protocol serializers that do not query database state.
- Low-level system IO operations that precede database initialization.

## Rationale

- Evidence demonstrates consistent consumption of crate::Db across document range mapping, location resolution, and symbol query endpoints.
- Standardizing on crate::Db provides a uniform query abstraction that decouples request dispatch from underlying database storage while facilitating incremental computation.
- Using a single database interface prevents duplicate file lookups and guarantees snapshot consistency during concurrent request processing.

## Consequences

Positive:

- Ensures unified snapshot consistency across document translation and symbol request handling.
- Decouples protocol endpoint implementations from concrete storage engine details, improving unit testability.
- Enables incremental query caching and reuse across distinct server subsystems.

Negative:

- Requires passing the database trait reference through request handling call stacks.
- Increases compile-time trait resolution complexity across crate boundaries.

## Alternatives

- Direct concrete database struct access across request handlers (rejected)
  Rejected because: Couples endpoint logic directly to storage internals, preventing modular testing and breaking incremental query boundaries.
  When valid: In single-file prototypes or trivial command-line tools without query caching requirements.
- Independent subsystem databases per endpoint category (rejected)
  Rejected because: Leads to fragmented state, duplicate parsing, and inconsistent snapshot views between document tracking and symbol lookups.
  When valid: In fully isolated multi-process microservices with zero shared memory requirements.

## Risks

- Wide database trait interfaces can become monolithic if too many responsibilities aggregate into crate::Db.
  Mitigation: Decompose crate::Db into composable supertraits scoped by functional domain.
  Owner: Language Server Engineering Team
- Holding database references across asynchronous boundaries may introduce lifetime and thread contention bottlenecks.
  Mitigation: Ensure queries borrow the database snapshot synchronously within isolated request tasks.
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
- Design request handlers to accept database references as trait bounds rather than concrete types to facilitate modular testing.
- Coordinate crate::Db query execution with position encoding components when mapping between protocol coordinates and internal text offsets.

## Continuation Context

Verify commands:

- Discover the workspace verification script from the repository configuration and execute the full test suite to validate database query interactions.
- Discover and run the project static analysis and linting verification commands to check trait compliance across server endpoint modules.

Accept when:

- All document range translation and symbol query handlers compile against crate::Db without referencing concrete database implementations.
- Automated test suites pass across document translation and server request handler modules.

## Enforcement

- Verified by: Automated continuous integration checks running repository build and test targets.
- Verified by: Peer code review confirming request handlers and document converters consume crate::Db exclusively.
- Violation handling: Pull requests introducing direct concrete database dependencies or bypassing crate::Db are blocked until refactored to trait interfaces.
- Exception process: Exceptions require approval from the language server architecture owners via tracked architectural review.
