---
version: 2
name: d3f65408-c341-48b2-949f-75b4814ca983-crate-db-db-database-module-adoption-before-implementing-updating-any-component-depending
description: "crate::db::Db Database Module Adoption: Before Implementing Updating Any Component Depending"
metadata:
  actual:
    adr_id: d3f65408-c341-48b2-949f-75b4814ca983
    status: accepted
    candidate_group_id: 183eb343-d88f-4de3-8dd0-df79fe6c56d7
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# crate::db::Db Database Module Adoption: Before Implementing Updating Any Component Depending

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/**`

## Context

- The language server runtime requires coordination between connection management, session state, and semantic request processing.
- Static analysis of server source code demonstrates that crate::db::Db is imported and consumed across both top-level server lifecycle orchestration and protocol request handling.
- Language protocol operations such as semantic token generation require consistent access to source text and project compilation databases.
- Centralizing database access behind crate::db::Db establishes an architectural boundary separating network transport from compiler query execution.

## Problem Statement

Language server protocol implementations must coordinate concurrent request processing with incremental semantic analysis and source code queries. Without a unified database abstraction, request handlers risk creating uncoordinated data caches or directly binding to internal storage structures, leading to state inconsistencies, cache invalidation bugs, and difficult-to-maintain session lifecycles.

## Decision

- **R-D3F65408-001** MUST: Before implementing or updating any component depending on versioned modules or interfaces, the consumer MUST inspect the repository lock artifact to determine and verify the exact resolved dependency versions.

## Policy Block

In scope:

- Server lifecycle management, session orchestration, and protocol request handlers that query source text or semantic data.

Out of scope:

- Network transport protocol framing and low-level socket communication that do not access source code or project semantic state.

## Rationale

- Adopting crate::db::Db as the unified database interface creates a cohesive query boundary between the server runtime session and individual request handlers.
- The evidence confirms crate::db::Db is present at both the entry point server runner and within specialized semantic token generation handlers, proving its role as an architectural backbone.
- Centralized database management enables incremental query computation, safe snapshotting, and consistent state distribution across concurrent language server requests.

## Consequences

Positive:

- Ensures consistent state observation across all language server protocol request handlers.
- Decouples protocol transport and connection handling from underlying source and compilation database implementations.
- Facilitates incremental recomputation and query caching through a standardized database abstraction.

Negative:

- Couples protocol request handler implementations to the centralized crate::db::Db query interfaces.
- Requires server lifecycle components to consistently thread database contexts or snapshots through session call graphs.

## Alternatives

- Direct Ad-Hoc Access to Subsystem Databases (rejected)
  Rejected because: Bypassing crate::db::Db fragments state management, breaks incremental query caching, and increases coupling between individual request handlers and low-level storage primitives.
  When valid: Valid only in isolated standalone utility scripts that do not execute within the language server runtime.
- Global Mutable Singleton Database Instance (rejected)
  Rejected because: A global mutable singleton introduces thread contention, complicates multi-session or snapshot testing, and violates explicit dependency passing principles.
  When valid: Valid only in single-threaded command-line tools without concurrent request execution.

## Risks

- Centralizing queries through crate::db::Db can create a bottleneck if database locking or synchronization primitives are misconfigured under concurrent protocol requests.
  Mitigation: Design crate::db::Db query interfaces to support snapshotting and immutable read access across concurrent request worker threads.
  Owner: Server Runtime Engineering Team
- Changes to crate::db::Db interface contracts can cause broad ripple effects across diverse request handler implementations.
  Mitigation: Expose granular sub-traits for specific query domains so handlers depend only on required query capabilities.
  Owner: Core Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure crate::db::Db instances or snapshots are threaded through server session state into request dispatch pipelines.
- Expose specific sub-traits on crate::db::Db for domain-specific query requirements such as project databases or source text lookup.

## Continuation Context

Verify commands:

- Discover the project's dependency manifest and lock artifact, and execute the repository's static analysis verification command to ensure crate::db::Db bindings compile without warnings.
- Discover and execute the repository's test runner suite across server runtime and request handler modules to verify database state consistency.

Accept when:

- All server runtime components and protocol request handlers pass type-checking and borrow verification when accessing crate::db::Db.
- The repository verification test suite executes cleanly with zero failures across modules integrating with crate::db::Db.

## Enforcement

- Verified by: Automated continuous integration build checks verifying type and trait conformance across all request handler modules.
- Verified by: Architecture and code review validating that new protocol requests consume crate::db::Db rather than external database instances.
- Violation handling: Pull requests introducing direct ad-hoc storage connections or bypassing crate::db::Db are blocked from merging until refactored to use the database abstraction.
- Exception process: Exceptions require documented justification demonstrating why an isolated storage mechanism is necessary and approval from the core architecture team.
