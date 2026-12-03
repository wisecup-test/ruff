---
version: 2
name: 0565a308-2bb2-46a3-aca1-d34d24d6f87f-lsp-server-errorcode-adoption-for-protocol-notification-handling-language-server-notification-handlers-preserve-document
description: "lsp_server ErrorCode Adoption for Protocol Notification Handling: Language Server Notification Handlers Preserve Document"
metadata:
  actual:
    adr_id: 0565a308-2bb2-46a3-aca1-d34d24d6f87f
    status: accepted
    candidate_group_id: bedafa8a-99f0-4ae6-a3ce-aa7e23d08e6d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# lsp_server ErrorCode Adoption for Protocol Notification Handling: Language Server Notification Handlers Preserve Document

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/notifications/**`

## Context

- The language server subsystem processes asynchronous notifications across text document and notebook lifecycle events.
- Notification handling requires consistent failure categorization adhering to protocol standards while interacting with session state.
- Inconsistent error representation across notification handlers leads to protocol divergence and unreliable client communication.

## Problem Statement

Language server notification handlers require a unified, protocol-compliant error categorization mechanism. Without standardized error representations, individual notification routines risk generating inconsistent error codes, impairing diagnostic coordination and client session synchronization.

## Decision

- **R-0565A308-001** SHOULD: Language server notification handlers SHOULD preserve document synchronization integrity across document lifecycle transitions by isolating session state mutations from error code dispatch.

## Policy Block

In scope:

- All notification handling routines managing client document and notebook events in the language server.
- Components translating internal session failure states into protocol-level error responses.

Out of scope:

- Request-response handlers managing distinct response payloads and client cancellation tokens outside notification flows.
- Internal domain operations that do not interface directly with language server protocol message serialization.

## Rationale

- Adopting `lsp_server::ErrorCode` standardizes protocol error mapping across all language server notification endpoints, guaranteeing protocol conformance.
- Integrating standard error codes with internal result types decouples internal session and document handling from client protocol serialization.
- Consistent error identification prevents divergence between document tracking state and client-facing notification responses.

## Consequences

Positive:

- Standardizes protocol error reporting across all text document and notebook notification handlers.
- Prevents state desynchronization by strictly categorizing protocol-level notification failure states.
- Decouples internal server document mutations from client-facing protocol error serialization.

Negative:

- Notification handlers must map internal domain failures into standard protocol error variants.
- Notification handling routines are coupled to the error model defined by the protocol server library.

## Alternatives

- Custom Domain Error Code Enumeration (rejected)
  Rejected because: Creating custom error enumerations duplicates protocol specifications and risks serializing invalid error codes to language clients.
  When valid: When implementing an internal subsystem isolated from language server protocol serialization boundaries.
- Silent Error Suppression in Notification Handlers (rejected)
  Rejected because: Suppressing notification failures leads to state desynchronization between client documents and server session state.
  When valid: When handling non-critical telemetry notifications where failure has no operational impact on server state.

## Risks

- Upstream changes in protocol error definitions across library versions could break existing error mapping logic.
  Mitigation: Verify upstream error enum variants against the repository lock artifact as mandated by the version grounding policy.
  Owner: Language Server Engineering Team
- Incomplete error mapping may cause internal failures to default to generic error codes, obscuring root causes.
  Mitigation: Maintain comprehensive test coverage validating that all internal domain errors map to appropriate protocol error codes.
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
- Developers should consult the public interface of `lsp_server::ErrorCode` to select standard error classifications corresponding to specific operational failures.
- Internal error results should be systematically translated into protocol error representations before completing notification execution.

## Continuation Context

Verify commands:

- Discover the repository build script and run automated test suites covering language server notification handlers.
- Execute the repository static analysis and linting verification scripts to ensure error code usage adheres to architecture guidelines.

Accept when:

- Verification test suites confirm all notification handlers map failure conditions through the adopted protocol error type.
- Static analysis verifies absence of unhandled or raw error escapes across all notification handling routines.

## Enforcement

- Verified by: Continuous integration test suites executing notification handler test cases.
- Verified by: Peer code review verifying protocol error code mappings in all notification endpoints.
- Violation handling: Code introducing non-standard error types or bypassing protocol error code mapping will be blocked during review.
- Exception process: Exceptions require architecture review and documented justification submitted via the project issue tracker prior to implementation.
