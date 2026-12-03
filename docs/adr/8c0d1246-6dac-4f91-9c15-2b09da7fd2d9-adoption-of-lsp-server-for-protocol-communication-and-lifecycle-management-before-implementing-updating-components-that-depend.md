---
version: 2
name: 8c0d1246-6dac-4f91-9c15-2b09da7fd2d9-adoption-of-lsp-server-for-protocol-communication-and-lifecycle-management-before-implementing-updating-components-that-depend
description: "Adoption of lsp_server for Protocol Communication and Lifecycle Management: Before Implementing Updating Components That Depend"
metadata:
  actual:
    adr_id: 8c0d1246-6dac-4f91-9c15-2b09da7fd2d9
    status: accepted
    candidate_group_id: 65069ed2-7242-4580-a847-9ebbf39e6e87
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# Adoption of lsp_server for Protocol Communication and Lifecycle Management: Before Implementing Updating Components That Depend

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/**`

## Context

- Language server implementations require standardized input and output transport handling, message framing, and lifecycle state management according to the Language Server Protocol specification.
- Directly managing raw byte streams and protocol framing increases maintenance complexity and risks specification drift across server components.
- The codebase standardizes protocol communication across server entrypoints and runtime execution modules using lsp_server::Connection.

## Problem Statement

Language server runtime components require a consistent, specification-compliant transport boundary to manage protocol initialization, message loops, and clean shutdown without coupling underlying communication mechanics to compiler database and session state.

## Decision

- **R-8C0D1246-001** MUST: Before implementing or updating components that depend on lsp_server, the consumer MUST inspect the repository dependency resolution lock artifact to identify the exact resolved version and verify API compatibility against the reference documentation for that version.

## Policy Block

In scope:

- Language server connection management, lifecycle control, and main event loop coordination.
- Modules responsible for server initialization, request dispatch, and graceful shutdown.

Out of scope:

- Internal static analysis, database indexing, and workspace file system abstraction layers that do not interact with client protocol communication.

## Rationale

- Standardizing on lsp_server::Connection encapsulates protocol framing and transport details, ensuring uniform lifecycle handling across entrypoints.
- Decoupling protocol transport from internal workspace database models enables independent evolution of server transport mechanics and language analysis routines.
- Evidence across server entrypoint and runtime modules shows consistent integration of lsp_server::Connection for coordinating server initialization and shutdown.

## Consequences

Positive:

- Provides a unified, specification-compliant boundary for protocol transport and connection state handling.
- Eliminates redundant protocol framing and transport boilerplate across server modules.
- Isolates workspace database operations and request scheduling from low-level communication channels.

Negative:

- Introduces an external dependency coupling for core protocol transport primitives.
- Constrains custom transport channel modifications to capabilities supported by the connection interface.

## Alternatives

- Custom in-house protocol transport and message framing implementation (rejected)
  Rejected because: Custom transport framing increases development overhead, maintenance costs, and risks protocol non-compliance.
  When valid: When specialized non-standard transports or unconventional binary protocols are required.
- Decoupled stream passing without a centralized connection abstraction (rejected)
  Rejected because: Direct stream passing scatters connection state management across multiple subsystems instead of centralizing lifecycle control.
  When valid: When building minimal stateless language tools that do not maintain persistent client sessions.

## Risks

- Breaking upstream changes in external connection library interfaces across major updates.
  Mitigation: Strict adherence to lock-version inspection and verification of release documentation prior to dependency upgrades.
  Owner: engineering team
- Unhandled connection panics or abnormal terminations bypassing cleanup routines.
  Mitigation: Enforce contextual error handling and structured shutdown reporting across server loop boundaries.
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
- Encapsulate connection instances within the server orchestration structure to govern lifetime and prevent premature disconnection.
- Ensure error handling routines wrap connection failures with contextual diagnostics before terminating server execution.

## Continuation Context

Verify commands:

- Discover and run the project test execution command targeting the language server test suite.
- Discover and execute the workspace static analysis and compile verification command to validate connection interface conformance.

Accept when:

- All test suites exercising language server initialization, request dispatch, and connection termination pass successfully.
- Static analysis and compiler checks succeed with zero diagnostics across server transport modules.

## Enforcement

- Verified by: Automated continuous integration checks executing repository test and lint pipelines.
- Verified by: Peer review verification ensuring new server features interface through the standardized connection boundary.
- Violation handling: Pull requests that bypass lsp_server::Connection for protocol communication are rejected.
- Violation handling: Direct transport framing additions outside the designated connection module must be refactored or reverted.
- Exception process: Architectural exception requests require submission of an architectural review request and approval from core server maintainers.
