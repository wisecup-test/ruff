---
version: 2
name: 184f8625-5b60-4012-99a7-9b3774ee603c-adopt-crate-server-api-diagnostics-publish-diagnostics-if-needed-for-document-notification-handlers-document-notification-handlers-bb9198e5c6e2bf53
description: "Adopt crate::server::api::diagnostics::publish_diagnostics_if_needed for Document Notification Handlers: Document Notification Handlers Modifying Lifecycle State"
metadata:
  actual:
    adr_id: 184f8625-5b60-4012-99a7-9b3774ee603c
    status: accepted
    candidate_group_id: 0df26432-8f5d-4aa7-938d-46734040e8d4
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# Adopt crate::server::api::diagnostics::publish_diagnostics_if_needed for Document Notification Handlers: Document Notification Handlers Modifying Lifecycle State

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/notifications/**`

## Context

- In language server notification handling, document state mutations trigger diagnostic recomputation and synchronization with connected client sessions.
- Direct invocation of disparate diagnostic routines across independent notification endpoints risks state divergence, redundant recomputations, and inconsistent error handling.
- The server API notification handlers establish a uniform dispatch point by routing post-mutation diagnostic publication through crate::server::api::diagnostics::publish_diagnostics_if_needed with shared Session access.

## Problem Statement

Document notification handlers processing lifecycle mutations require a standardized, idempotent mechanism to evaluate and publish diagnostics to connected clients without duplicating session synchronization logic or diverging in error management across distinct notification endpoints.

## Decision

- **R-184F8625-001** MUST: All document notification handlers modifying document lifecycle state MUST route diagnostic publication requests exclusively through crate::server::api::diagnostics::publish_diagnostics_if_needed.

## Policy Block

In scope:

- Notification handlers responding to client document lifecycle events including opening, changing, and saving documents.
- Server API handlers managing document synchronization state within active client sessions.

Out of scope:

- Read-only server request endpoints that do not mutate document buffer state.
- Non-document notification events that do not trigger syntax, semantic, or lint analysis.

## Rationale

- Routing diagnostic emission through crate::server::api::diagnostics::publish_diagnostics_if_needed unifies client communication, preventing inconsistent diagnostic state across open, change, and save operations.
- Passing crate::session::Session encapsulates client connection and document cache details, isolating notification dispatchers from internal synchronization semantics.
- Standardizing on crate::server::Result enforces consistent error propagation across the notification subsystem.

## Consequences

Positive:

- Guarantees consistent diagnostic state synchronization across all document lifecycle notifications.
- Eliminates code duplication by centralizing diagnostic dispatch and filtering logic.
- Maintains uniform error handling semantics via crate::server::Result.

Negative:

- Couples document notification handlers directly to the diagnostic synchronization lifecycle.
- Requires notification handlers to maintain access to the shared session and client context.

## Alternatives

- Inline diagnostic computation and publishing directly within each notification handler (rejected)
  Rejected because: Duplicates client communication logic and leads to divergent diagnostic behavior between document open, change, and save events.
  When valid: Valid only in single-file prototypes without shared session state.
- Background decoupled event queue for asynchronous diagnostic polling (deferred)
  Rejected because: Introduces asynchronous scheduling complexity and eventual consistency race conditions not warranted by the current notification architecture.
  When valid: Valid if diagnostic recomputation latency blocks responsive notification acknowledgment.

## Risks

- Excessive or redundant diagnostic publishing if notifications trigger rapid successive invocations
  Mitigation: Implement debouncing and state comparison within publish_diagnostics_if_needed to short-circuit unneeded publications
  Owner: engineering team
- Session lock contention during concurrent notification processing
  Mitigation: Ensure session access patterns within diagnostics routines favor granular, non-blocking reads where possible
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
- Ensure document state mutations in the active session complete prior to calling publish_diagnostics_if_needed so diagnostics reflect the latest buffer contents.
- Verify that error results returned by publish_diagnostics_if_needed are handled appropriately according to the notification protocol specification.

## Continuation Context

Verify commands:

- Discover and run the project test suite to verify document notification handlers properly trigger diagnostic synchronization.
- Discover and execute the project compilation and static analysis checks to ensure all notification endpoints comply with the publish_diagnostics_if_needed signature and Result return requirements.

Accept when:

- All document notification handlers invoke publish_diagnostics_if_needed following document state mutation.
- The project test suite and static analysis checks pass with zero errors.

## Enforcement

- Verified by: Automated continuous integration checks executing the project test suite and static analysis.
- Verified by: Peer code review on all pull requests modifying server notification handlers.
- Violation handling: Pull requests omitting publish_diagnostics_if_needed in lifecycle notification handlers are blocked at review.
- Violation handling: Violations discovered in main branches must be rectified before subsequent release builds.
- Exception process: Exceptions require documented architectural justification and explicit approval from the server architecture maintainers.
