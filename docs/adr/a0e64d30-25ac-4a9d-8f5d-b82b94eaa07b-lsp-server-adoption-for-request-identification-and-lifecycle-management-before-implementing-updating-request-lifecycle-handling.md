---
version: 2
name: a0e64d30-25ac-4a9d-8f5d-b82b94eaa07b-lsp-server-adoption-for-request-identification-and-lifecycle-management-before-implementing-updating-request-lifecycle-handling
description: "lsp_server Adoption for Request Identification and Lifecycle Management: Before Implementing Updating Request Lifecycle Handling"
metadata:
  actual:
    adr_id: a0e64d30-25ac-4a9d-8f5d-b82b94eaa07b
    status: accepted
    candidate_group_id: be559db4-5c47-443d-97dc-24fae85e2d1c
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/**
      - src/session/**
---

# lsp_server Adoption for Request Identification and Lifecycle Management: Before Implementing Updating Request Lifecycle Handling

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/**`
- `src/session/**`

## Context

- The language server coordinates concurrent client requests, cancellations, and background diagnostic tasks across asynchronous threads.
- Client-server communication adheres to the Language Server Protocol where incoming requests carry explicit identifiers that govern response routing and cancellation.
- Subsystems including task scheduling, request tracking queues, and diagnostic workers require a consistent request correlation key across execution boundaries.

## Problem Statement

Asynchronous language server operations risk race conditions, orphaned background tasks, and unroutable client responses when cancellation notifications or errors cannot be mapped back to the originating client request. The server requires a standardized, protocol-compliant identifier type across all scheduling, session management, and notification handling components to ensure deterministic lifecycle tracking.

## Decision

- **R-A0E64D30-001** MUST: Before implementing or updating request lifecycle handling, consumers MUST discover the repository dependency resolution artifact to verify the locked version of the adopted protocol library and consult the documentation for that resolved version.

## Policy Block

In scope:

- Incoming Language Server Protocol client requests and cancellations processed within the server subsystem.
- Session request queues, task scheduler definitions, and asynchronous API request handlers.

Out of scope:

- Internal background computations and maintenance jobs initiated by the server without a client request origin.
- Protocol notifications that do not carry request identifiers according to the specification.

## Rationale

- Adopting lsp_server::RequestId across the request queue, scheduler, and API traits establishes a uniform correlation identity across asynchronous boundaries without manual type conversions.
- Direct integration with protocol types allows cancellation notifications such as CancelNotification to locate and abort in-flight tasks deterministically.
- Logging errors alongside the exact request identifier provides traceable debugging telemetry when client requests encounter server-side failures.

## Consequences

Positive:

- Guarantees deterministic routing of responses and cancellations between the client and asynchronous background tasks.
- Eliminates duplicate or ad-hoc identifier representations across server modules.
- Facilitates structured diagnostic and error tracing tied directly to client-originated requests.

Negative:

- Couples internal task scheduling and session queuing structures directly to external protocol types.
- Requires internal tasks that originate without a client request to adapt or bypass request-bound queuing abstractions.

## Alternatives

- Custom Internal Request Identifier Type (rejected)
  Rejected because: Introducing an internal identifier requires bidirectional conversion layers between protocol boundaries and internal queues, adding runtime translation overhead and synchronization complexity.
  When valid: Valid when supporting multiple distinct client protocol specifications that use incompatible request identifier formats.
- String-Only Correlation Keys (rejected)
  Rejected because: Protocol request identifiers can be integers or strings; flattening all identifiers into plain strings loses type precision and requires unnecessary string allocations on every request.
  When valid: Valid in distributed logging systems where telemetry sinks accept only textual metadata.

## Risks

- Protocol library updates modifying the internal structure or enum representation of RequestId could force breaking changes across scheduling and session modules.
  Mitigation: Encapsulate direct field inspections behind session handler interfaces and lock library dependencies deterministically.
  Owner: Server Engineering Team
- Request cancellation race conditions where a cancel notification arrives after the corresponding task has finished executing.
  Mitigation: Design the session request queue to atomically remove handlers upon completion and ignore stale cancellation tokens gracefully.
  Owner: Server Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Correlate client request lifetimes by passing the request identifier through scheduling task structures and session request queues to ensure cancellation notifications correctly match active background jobs.
- Format failure logging with the active request identifier to maintain traceability when requests fail across asynchronous dispatch boundaries.

## Continuation Context

Verify commands:

- Discover and execute the repository test runner targeting the language server request handling and session test suites.
- Discover and execute the repository static analysis and linting suite to verify protocol trait compliance.

Accept when:

- All asynchronous request traits, cancellation handlers, and task queues correlate requests using lsp_server::RequestId.
- Automated session and request verification suites confirm that cancellation notifications abort active tasks matching the request identifier.
- Static analysis and type verification suites pass without unresolved protocol identifier conversion warnings or type errors.

## Enforcement

- Verified by: Continuous integration test suites validating request scheduling and cancellation handling.
- Verified by: Static analysis checks ensuring no ad-hoc identifier wrapper types bypass protocol request handling traits.
- Verified by: Peer code review for all new request handler implementations.
- Violation handling: Pull requests introducing divergent request identifiers or bypassing request queue correlation will be rejected during review.
- Violation handling: Compilation or test failures in request dispatch and cancellation suites block automated merging.
- Exception process: Exceptions for non-protocol internal tasks must be submitted via an architectural review and documented with isolated queue boundaries.
