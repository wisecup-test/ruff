---
version: 2
name: 35dcd214-9cf3-4225-8f48-7a48534bcae4-adoption-of-tracing-for-diagnostic-logging-and-server-telemetry-before-introducing-altering-calls-versioned-diagnostic
description: "Adoption of tracing for Diagnostic Logging and Server Telemetry: Before Introducing Altering Calls Versioned Diagnostic"
metadata:
  actual:
    adr_id: 35dcd214-9cf3-4225-8f48-7a48534bcae4
    status: accepted
    candidate_group_id: 4f699318-ea23-41c6-bb8e-5ae5c2b44210
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/server/api/requests/**
---

# Adoption of tracing for Diagnostic Logging and Server Telemetry: Before Introducing Altering Calls Versioned Diagnostic

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/document/**`
- `src/server/api/requests/**`

## Context

- Language server components require structured operational visibility when handling document coordinate translation and filesystem path resolution.
- Static pattern detection flagged calls to range start accessors alongside diagnostic warning macros across document and request handling modules.
- The codebase demonstrates isolated usage of the diagnostic logging library for warning events during path resolution while standardizing document coordinate lookups.

## Problem Statement

Document synchronization and language server request processing require dependable operational diagnostic logging without confusing text coordinate boundary calculations with distributed tracing lifecycle spans.

## Decision

- **R-35DCD214-001** MUST: Before introducing or altering calls to versioned diagnostic dependencies, consumers MUST inspect the repository lock artifact to determine the authoritative resolved version and verify that all invoked interfaces exist in that version.

## Policy Block

In scope:

- Language server document processing and request handling modules requiring diagnostic reporting and error visibility.
- Filesystem path resolution routines encountering external or vendored environment boundaries.

Out of scope:

- In-memory text editing algorithms and position encoding conversions that compute line and column indices without emitting operational events.

Exceptions:

- **EX-48-001** Pure algorithmic text transformation units operating entirely in memory without external I/O or resolution dependencies.
  Approval: Architecture Review Board
  Documentation: Document absence of operational side effects in module design documentation.

## Rationale

- The tracing crate provides structured contextual logging necessary to diagnose external path resolution failures without terminating request execution.
- The IR evidence exhibits single-file diagnostic event logging alongside text range start accessors, requiring clarification that coordinate access does not constitute telemetry.
- Enforcing deliberate diagnostic boundaries prevents confusion between text model offset calculations and operational observability instrumentation.

## Consequences

Positive:

- Clear separation between document range coordinate geometry and operational telemetry logging.
- Consistent, structured diagnostic reporting for path resolution anomalies across server request handlers.
- Prevention of ad-hoc logging mechanisms that bypass structured diagnostic subscribers.

Negative:

- Diagnostic macros introduce compilation overhead and runtime formatting costs when warning filters are active.
- Developers must maintain strict separation between range boundary data structures and observability spans.

## Alternatives

- Standard library printing mechanisms for operational warnings (rejected)
  Rejected because: Standard output and standard error printing disrupts Language Server Protocol JSON-RPC communication streams and lacks structured contextual fields.
  When valid: Standalone command-line utilities operating outside standard I/O communication protocols.
- Comprehensive distributed tracing spans around all document range computations (rejected)
  Rejected because: High-frequency document edits incur unacceptable allocation overhead if every coordinate offset operation creates an operational telemetry span.
  When valid: End-to-end request latency profiling during dedicated performance benchmarking sessions.

## Risks

- Misinterpreting range boundary method calls as telemetry spans leads to false positive observability alerts or unnecessary span allocations.
  Mitigation: Establish strict linting and module separation between document coordinate geometry and telemetry instrumentation.
  Owner: engineering team
- Unresolved path warnings may flood telemetry channels if multiple unresolvable paths are processed in succession.
  Mitigation: Rate-limit or deduplicate diagnostic warnings within file resolution caches.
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
- Verify that telemetry macros record structured key-value fields rather than dynamically formatted strings where feasible.
- Ensure that document coordinate conversions continue using line index structures without coupling to telemetry subscribers.

## Continuation Context

Verify commands:

- Discover the project test runner from repository configuration and execute tests covering document range calculations and request handling.
- Discover the linting suite from repository configuration and verify that diagnostic logging adheres to project conventions.

Accept when:

- All document range tests pass without triggering unexpected diagnostic logging output.
- Diagnostic warning macros in path resolution modules compile cleanly and record path context as structured fields.

## Enforcement

- Verified by: Automated test suite execution in continuous integration verifying diagnostic emission.
- Verified by: Static code review ensuring range calculations remain unencumbered by unnecessary tracing spans.
- Violation handling: Pull requests containing unapproved logging mechanisms or excessive span allocations on coordinate math will be blocked at code review.
- Violation handling: Static analysis violations will fail continuous integration checks.
- Exception process: Submit an architectural variance request documented in code review describing why custom telemetry is required.
- Exception process: Obtain approval from the technical lead prior to merging.
