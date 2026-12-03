---
version: 2
name: af78b27f-fd2c-461f-8d2e-00d3abb3c9e2-adoption-of-crate-session-session-for-language-server-state-coordination-handlers-performing-document-modifications-trigger-diagnostic
description: "Adoption of crate::session::Session for Language Server State Coordination: Handlers Performing Document Modifications Trigger Diagnostic"
metadata:
  actual:
    adr_id: af78b27f-fd2c-461f-8d2e-00d3abb3c9e2
    status: accepted
    candidate_group_id: c8e43609-c693-463d-bc71-789d488644b2
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# Adoption of crate::session::Session for Language Server State Coordination: Handlers Performing Document Modifications Trigger Diagnostic

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/**`

## Context

- Language server notification and request handling requires uniform coordination of document buffers, notebook documents, workspace folders, and client communications across protocol endpoints.
- Rather than permitting decentralized state manipulation or passing fragmented subsystem handles, the server API layer routes protocol operations through a centralized internal session module.
- Evidence across multiple notification and request handlers substantiates the systematic use of crate::session::Session alongside standardized handler result types such as crate::server::Result and crate::server::api::LSPResult.
- Read-only protocol interactions, such as document diagnostic computations, isolate access using snapshot representations such as crate::session::DocumentSnapshot to prevent lock contention and unintended mutation.

## Problem Statement

Decentralized or ad-hoc state access within Language Server Protocol notification and request endpoints leads to fragmented document synchronization, inconsistent workspace state, and race conditions during concurrent client interactions. The server architecture requires a unified, thread-safe abstraction that encapsulates workspace configuration, open document buffers, and client messaging while presenting a uniform contract for protocol handlers.

## Decision

- **R-AF78B27F-001** SHOULD: Handlers performing document modifications SHOULD trigger diagnostic publication via crate::server::api::diagnostics::publish_diagnostics_if_needed or crate::server::api::diagnostics::publish_diagnostics to ensure client synchronization.

## Policy Block

In scope:

- Language server protocol notification handlers implementing document, notebook, and workspace event processing.
- Language server protocol request handlers querying document state, diagnostics, or workspace configurations.

Out of scope:

- Low-level transport serialization and deserialization routines independent of session state.
- Standalone utility modules that operate on pure data without requiring access to session context or client connections.

## Rationale

- Evidence across 11 protocol handler modules demonstrates a consistent architectural boundary where crate::session::Session encapsulates mutable state while crate::session::DocumentSnapshot provides point-in-time isolation.
- Standardizing handler return signatures on crate::server::Result ensures uniform translation of internal domain failures into appropriate language server protocol error responses.
- Isolating client interactions through crate::session::client::Client prevents divergent communication patterns and guarantees protocol compliance across disparate notification types.

## Consequences

Positive:

- Provides centralized, consistent state transitions for documents, notebooks, and workspace folders across all protocol handlers.
- Prevents concurrency issues by separating mutable session operations from immutable document snapshot queries.
- Standardizes error handling and diagnostics publishing across all notification and request endpoints.

Negative:

- Requires all new protocol handlers to conform to session parameter conventions and return types, increasing boilerplate for simple handlers.
- State centralization in crate::session::Session risks creating a high-traffic coordination bottleneck if session lock durations are not carefully bounded.

## Alternatives

- Direct handler access to shared global state or individual subsystem mutexes (rejected)
  Rejected because: Exposing raw mutexes or global variables across individual handlers increases the risk of deadlocks, inconsistent state mutations, and uncoordinated client notifications.
  When valid: Valid only in trivial standalone tools without asynchronous notification cycles or concurrent request processing.
- Decentralized actor-based state distribution where each document maintains its own state actor (rejected)
  Rejected because: Significantly increases message passing complexity and complicates cross-document operations such as multi-file diagnostic passes and workspace folder synchronization.
  When valid: Valid in massively distributed systems where language analysis workloads are partitioned across separate network nodes.

## Risks

- Lock contention on crate::session::Session during high-frequency notification bursts could degrade server responsiveness.
  Mitigation: Utilize crate::session::DocumentSnapshot for compute-heavy or read-only operations to minimize the duration of mutable session access.
  Owner: Language Server Engineering Team
- Failure to trigger diagnostics after state-modifying notifications can lead to stale diagnostic states in the client editor.
  Mitigation: Enforce diagnostic publication checks in handler review and automated integration tests.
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
- When authoring new notification endpoints, pass mutable session references into helper routines and ensure all document mutations are paired with corresponding diagnostic evaluation calls.
- For computationally expensive read requests such as diagnostics computation, extract a snapshot from the session before performing heavy analysis to allow concurrent notification processing.

## Continuation Context

Verify commands:

- Discover and run the project test suite across all server API notification and request handler modules.
- Discover and run the repository static analysis and linting checks to ensure handler signatures conform to session and result conventions.

Accept when:

- All unit and integration tests for notification and request handlers pass without errors.
- Handler functions take crate::session::Session or crate::session::DocumentSnapshot and return crate::server::Result consistently across the server API subsystem.

## Enforcement

- Verified by: Automated continuous integration build checks verifying compilation and test execution.
- Verified by: Peer code review auditing all new or modified protocol handler implementations for session state compliance.
- Violation handling: Pull requests introducing direct global state manipulation or non-conforming handler signatures will be blocked until refactored to use the session module.
- Exception process: Exceptions must be documented in an architectural review proposal and approved by the language server maintainers.
