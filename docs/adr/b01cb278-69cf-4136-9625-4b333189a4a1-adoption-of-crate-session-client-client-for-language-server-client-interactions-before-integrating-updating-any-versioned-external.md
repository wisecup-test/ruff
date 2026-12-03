---
version: 2
name: b01cb278-69cf-4136-9625-4b333189a4a1-adoption-of-crate-session-client-client-for-language-server-client-interactions-before-integrating-updating-any-versioned-external
description: "Adoption of crate::session::client::Client for Language Server Client Interactions: Before Integrating Updating Any Versioned External"
metadata:
  actual:
    adr_id: b01cb278-69cf-4136-9625-4b333189a4a1
    status: accepted
    candidate_group_id: 0ee7d464-1b4f-4a59-9645-98dbbde8db7f
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
---

# Adoption of crate::session::client::Client for Language Server Client Interactions: Before Integrating Updating Any Versioned External

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/**`

## Context

- The language server implementation handles numerous incoming client requests, notifications, and scheduled background tasks.
- Directly writing raw protocol payloads from individual handlers causes code duplication, thread contention, and protocol framing fragility.
- The codebase establishes crate::session::client::Client across twenty-three source modules to encapsulate outbound notifications, progress reporting, and response dispatches.
- Pairing crate::session::client::Client with session snapshots allows concurrent query processing while preserving structured communication with the editor.

## Problem Statement

Decentralized communication between server request handlers and editor clients introduces transport coupling, inconsistent progress reporting, and synchronization hazards during concurrent request handling. A centralized client module is required to standardize client interactions and decouple protocol transport from semantic analysis engines.

## Decision

- **R-B01CB278-001** MUST: Before integrating or updating any versioned external dependencies that interact with client session lifecycles, developers MUST inspect the repository lock artifact to determine the exact resolved dependency version.

## Policy Block

In scope:

- All language server protocol request handlers and notification handlers.
- Scheduled background tasks and work progress reporting mechanisms.
- Session state lifecycle management and snapshot generation routines.

Out of scope:

- Pure syntactic and semantic query functions that operate solely on immutable project databases.
- Internal compiler data structures and intermediate representation definitions independent of client communication.

## Rationale

- Centralizing outbound client communication in crate::session::client::Client ensures consistent protocol framing and predictable message ordering across all server handlers.
- Decoupling transport interactions from query logic enables handlers to focus on analysis while delegating progress updates and diagnostics to the client module.
- Integrating client instances with snapshot-based session states supports lock-free concurrent request execution across worker threads.

## Consequences

Positive:

- Uniform client communication interface across all request and notification endpoints.
- Decoupled architecture separating semantic query routines from protocol transport mechanics.
- Simplified progress reporting and diagnostics dispatching across scheduled background tasks.

Negative:

- Additional architectural indirection required when introducing new protocol capabilities or notification types.
- Handlers must manage lifecycle references to client handles and session snapshots simultaneously.

## Alternatives

- Direct raw transport stream writes from individual message handlers (rejected)
  Rejected because: Bypassing a unified client abstraction causes protocol message interleaving, complicates concurrency management, and couples protocol formatting to business handlers.
  When valid: Valid only in minimal single-threaded test stubs without concurrent message scheduling.
- Global singleton client instance accessed via process-wide static references (rejected)
  Rejected because: Global static state impedes test isolation, prevents multi-client configurations, and complicates deterministic session lifecycle teardown.
  When valid: Valid only in single-tenant command-line utilities without lifecycle boundaries.
- Dedicated message dispatch actor communicating via asynchronous channels (deferred)
  Rejected because: The current client abstraction provides sufficient dispatch guarantees with lower synchronization overhead.
  When valid: Valid when client backpressure and socket write saturation require dedicated thread isolation.

## Risks

- Contention or bottlenecks if client messaging synchronization blocks worker execution threads.
  Mitigation: Pass lightweight snapshot references and decouple asynchronous progress updates from synchronous query execution paths.
  Owner: Engineering team
- Handler divergence if new endpoints bypass client abstractions for bespoke message patterns.
  Mitigation: Enforce request handler interface traits requiring client abstraction injection across all registration points.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When implementing new language server request handlers, declare handler signatures that accept crate::session::client::Client and relevant session snapshots to ensure thread-safe client interaction.
- Coordinate long-running operations with client progress indicators using dedicated progress token methods exposed by the client abstraction.

## Continuation Context

Verify commands:

- Discover the workspace verification script or test runner from repository configuration and execute the suite.
- Run static analysis and trait implementation checks using the repository verification harness.

Accept when:

- All request handlers and notification handlers dispatch client messages exclusively through crate::session::client::Client.
- The discovered repository test and verification harness completes with zero errors.

## Enforcement

- Verified by: Automated continuous integration pipeline running full test and lint suites.
- Verified by: Peer code review verifying adherence to handler traits and client abstraction usage.
- Violation handling: Pull requests bypassing the client module or directly manipulating transport channels will be blocked from merging.
- Exception process: Exceptions require documented architectural approval and justification detailing why the standardized client module cannot support the required transport behavior.
