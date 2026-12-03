---
version: 2
name: b9489a86-7447-4ed3-afa6-09f612af2de1-adoption-of-lsp-server-for-protocol-error-handling-and-server-api-handlers-document-lifecycle-notifications-mutating-session-state
description: "Adoption of lsp_server for Protocol Error Handling and Server API Handlers: Document Lifecycle Notifications Mutating Session State"
metadata:
  actual:
    adr_id: b9489a86-7447-4ed3-afa6-09f612af2de1
    status: accepted
    candidate_group_id: 17141b1d-2f0d-40c8-a965-d2e883d27d9d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# Adoption of lsp_server for Protocol Error Handling and Server API Handlers: Document Lifecycle Notifications Mutating Session State

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/**`

## Context

- Language server protocol handlers must process incoming client notifications and requests while translating domain-level failures into compliant protocol errors.
- Internal request and notification endpoints require a uniform execution model to isolate session state, manage notebook and text document lifecycles, and publish diagnostics consistently.
- Handlers in the server API subsystem adopt lsp_server error code structures and shared result abstractions to establish explicit protocol boundaries without duplicating error-formatting logic.

## Problem Statement

Inconsistent error reporting and ad-hoc response structures across language server notification and request handlers risk protocol non-compliance, client desynchronization, and scattered failure handling across document lifecycle workflows.

## Decision

- **R-B9489A86-001** SHOULD: Document lifecycle notifications mutating session state SHOULD trigger diagnostic updates using crate::server::api::diagnostics helper routines rather than dispatching custom notification channels.

## Policy Block

In scope:

- Implementation of Language Server Protocol request handlers and notification consumers within the server API layer.
- Error conversion, session mutation, and diagnostic publishing associated with text document and notebook document lifecycle events.

Out of scope:

- Low-level transport streaming and process lifecycle management outside the server API module.
- Language-agnostic utility functions not interfacing with Language Server Protocol messages.

## Rationale

- The pattern is substantiated across six server API handlers where crate::server::api::LSPResult and lsp_server::ErrorCode are consistently deployed for response and error synthesis.
- Centralizing error translation around lsp_server error definitions guarantees compliance with the Language Server Protocol specification across disparate document notification types.
- Employing shared traits such as SyncRequestHandler and common result wrappers prevents divergent error envelopes and state corruption across asynchronous and synchronous handlers.

## Consequences

Positive:

- Standardized protocol error reporting eliminates malformed JSON-RPC error responses across all registered endpoints.
- Uniform handler signatures simplify adding new document and notebook notification endpoints.
- Decouples protocol translation mechanics from session state mutations and diagnostic publishing routines.

Negative:

- Handler implementations become tightly bound to the lsp_server protocol error representation.
- Internal domain errors must be systematically mapped to protocol error codes even when no direct protocol equivalent exists.

## Alternatives

- Ad-hoc manual serialization of JSON-RPC error structures per notification and request handler (rejected)
  Rejected because: Introduces significant risk of protocol divergence, missing error fields, and duplicate serialization logic across endpoints.
  When valid: Only viable in minimal standalone prototypes with a single protocol endpoint.
- Complete abstraction layer hiding all lsp_server data types behind a proprietary protocol gateway (rejected)
  Rejected because: Increases architectural complexity and introduces unnecessary mapping layers without providing tangible runtime isolation benefits for a dedicated language server.
  When valid: Valid when supporting multiple distinct language protocols beyond the Language Server Protocol simultaneously.

## Risks

- Upstream changes in lsp_server error handling or types could break server API handler interfaces.
  Mitigation: Pin exact dependency versions through the repository lock artifact and isolate upstream error mapping within crate::server::api.
  Owner: Language Server Engineering Team
- Improper mapping of novel internal domain errors to generic lsp_server error codes may obscure root causes for client editors.
  Mitigation: Define centralized domain error conversion tables that map internal failures to the most specific applicable protocol error codes.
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
- New language server request handlers should implement the designated request trait and return the common result abstraction to participate in unified dispatch.
- Notification handlers performing session state changes should invoke the diagnostic publication utilities to preserve synchronization with the connected client.

## Continuation Context

Verify commands:

- Discover the workspace build tool from the repository root manifest and run the primary test suite.
- Execute the workspace static analysis and linting verification scripts to validate protocol type compliance.

Accept when:

- All unit and integration tests for request handlers and notification consumers pass with zero failures.
- Static analysis checks confirm no raw protocol error structures are instantiated outside the designated API abstractions.

## Enforcement

- Verified by: Automated continuous integration pipeline executing compiler checks and test suites.
- Verified by: Peer code review verifying adherence to handler traits and result type usage.
- Violation handling: Pull requests introducing unmapped errors or custom response wrappers will be blocked by continuous integration.
- Violation handling: Non-compliant handlers must be refactored to return the standard result type and use protocol error codes.
- Exception process: Exceptions require documented architectural approval demonstrating why the standard protocol error model cannot accommodate the handler requirements.
