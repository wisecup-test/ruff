---
version: 2
name: caaafcea-6e8b-40f6-ac8a-f9b1dbb41e2e-adopt-crate-session-internal-module-for-language-server-state-and-lifecycle-management-before-utilizing-extending-any-external-internal
description: "Adopt crate::Session Internal Module for Language Server State and Lifecycle Management: Before Utilizing Extending Any External Internal"
metadata:
  actual:
    adr_id: caaafcea-6e8b-40f6-ac8a-f9b1dbb41e2e
    status: accepted
    candidate_group_id: 4da9aa19-dfe8-4a9e-bece-73900d4cfff2
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
      - src/session/**
---

# Adopt crate::Session Internal Module for Language Server State and Lifecycle Management: Before Utilizing Extending Any External Internal

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/requests/**`
- `src/session/**`

## Context

- Language server protocol implementations require shared coordination between incoming client request handlers and outgoing notification channels.
- Decentralized state access across asynchronous request processing leads to synchronization inconsistencies and uncontrolled shutdown sequences.
- A unified internal session module provides an authoritative boundary to coordinate server state, client communications, and lifecycle termination.

## Problem Statement

Without a centralized session coordination module, language server request handlers and client transport abstractions directly mutate disparate server components, risking race conditions, uncoordinated shutdown flows, and fragmented client connection state.

## Decision

- **R-CAAAFCEA-001** MUST: Before utilizing or extending any external or internal dependency supporting the session infrastructure, the consumer MUST discover the ecosystem lock artifact and verify the exact resolved version against authoritative documentation.

## Policy Block

In scope:

- Server API request handlers and client communication subsystems within the language server crate
- Subsystems coordinating session lifecycle, server shutdown, and active client session state

Out of scope:

- Pure computational routines and formatting utilities that operate without session context or client interaction
- Stateless protocol serialization and deserialization primitives independent of session state

## Rationale

- Evidence across server request handlers and client communication modules shows crate::Session functioning as the primary structural boundary for session lifecycle management.
- Routing server request workflows through crate::Session ensures that shutdown signals and client message dispatch remain synchronized across asynchronous boundaries.
- Consolidating client communication under crate::Session isolates connection failure handling and protocol reporting from individual request handling logic.

## Consequences

Positive:

- Centralizes server lifecycle transitions, preventing dangling background tasks and partial shutdown states.
- Decouples specific request logic from the underlying client communication transport channels.
- Provides a single architectural boundary for session-scoped data structures and workspace diagnostics.

Negative:

- Introduces an indirection layer that all incoming protocol requests must traverse to access server resources.
- Increases coupling of request handlers to the crate::Session interface contract, requiring coordinated interface changes.

## Alternatives

- Decentralized State Mutation via Direct Component Access (rejected)
  Rejected because: Allowing individual request handlers to directly control transport channels and database states creates tight coupling and race conditions during server lifecycle transitions.
  When valid: Simple single-threaded command-line tools without interactive communication channels or asynchronous lifecycle stages.
- Global Static State Storage (rejected)
  Rejected because: Global statics obstruct multi-session server isolation and complicate deterministic tear-down during shutdown.
  When valid: Trivial single-execution utilities where process exit is the sole lifecycle cleanup mechanism.

## Risks

- Contention or synchronization bottlenecks on the central crate::Session instance under high-concurrency client requests.
  Mitigation: Design internal session fields with granular read-write synchronization locks or message-passing channels.
  Owner: engineering team
- Client channel disconnection during active request processing causing cascading dispatch failures.
  Mitigation: Enforce structured error handling and connection status verification within the client session wrapper.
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
- Expose structured methods on crate::Session for client request dispatch, notification routing, and shutdown sequencing to prevent direct field exposure.
- Ensure client sender termination is cleanly propagated through crate::Session during server shutdown.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting suite to confirm compliant usage of crate::Session across request handlers.
- Discover and execute the project automated test suite to validate session lifecycle management and client communication termination.

Accept when:

- All request handlers and client modules compile without warnings while referencing crate::Session according to architectural rules.
- Automated test suites pass successfully, verifying that server shutdown requests cleanly terminate client communication channels.

## Enforcement

- Verified by: Continuous integration automated test runs and compile-time type verification
- Verified by: Peer code review for all new request handler and session component modifications
- Violation handling: Code that accesses client transport or lifecycle state outside crate::Session is flagged during review and blocked from merge.
- Violation handling: Architectural violations identified in static analysis fail automated pipeline builds.
- Exception process: Submit an architectural change proposal detailing why a component requires direct transport access outside crate::Session.
- Exception process: Approval from lead server maintainers is required before introducing any out-of-band communication pathways.
