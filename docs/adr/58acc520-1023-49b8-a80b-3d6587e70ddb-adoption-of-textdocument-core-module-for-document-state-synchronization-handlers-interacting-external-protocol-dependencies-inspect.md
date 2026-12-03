---
version: 2
name: 58acc520-1023-49b8-a80b-3d6587e70ddb-adoption-of-textdocument-core-module-for-document-state-synchronization-handlers-interacting-external-protocol-dependencies-inspect
description: "Adoption of TextDocument Core Module for Document State Synchronization: Handlers Interacting External Protocol Dependencies Inspect"
metadata:
  actual:
    adr_id: 58acc520-1023-49b8-a80b-3d6587e70ddb
    status: accepted
    candidate_group_id: 974a2504-e743-47b1-b3fa-63b45ec76a8c
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/notifications/**
---

# Adoption of TextDocument Core Module for Document State Synchronization: Handlers Interacting External Protocol Dependencies Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/notifications/**`

## Context

- The language server notification layer handles document lifecycle events originating from diverse client workflows including standard text buffers and interactive notebook environments.
- In-memory document synchronization requires a consistent internal model to manage text state and trigger diagnostic publishing without coupling handlers to transport details.
- Notification handlers across the API surface share common requirements for session state retrieval, document instantiation, and uniform error reporting.

## Problem Statement

Handling document open notifications across diverse document types without a unified abstraction produces fragmented buffer representations, inconsistent diagnostic triggering, and incompatible error propagation across server endpoints.

## Decision

- **R-58ACC520-001** MUST: Handlers interacting with external protocol dependencies MUST inspect the repository lock artifact to determine and verify the exact resolved dependency version prior to consuming protocol error codes.

## Policy Block

In scope:

- Notification handlers within the language server API layer handling document open events.
- Document lifecycle modules managing in-memory text representation and notebook synchronization.

Out of scope:

- Request handlers executing read-only semantic queries without modifying document buffers.
- Transport serialization and deserialization layers operating prior to notification dispatch.

## Rationale

- Adopting the internal TextDocument module as the canonical document abstraction provides consistent document synchronization semantics across standard text and notebook files.
- Routing results through the standardized server Result type eliminates divergent error formats across notification endpoints.
- Centralizing diagnostic publication via dedicated diagnostic routines upon document initialization ensures consistent editor feedback across document varieties.

## Consequences

Positive:

- Establishes a single source of truth for in-memory document state across distinct editor notification flows.
- Normalizes error propagation across notification handlers through the common server Result interface.
- Decouples low-level protocol notification ingestion from downstream diagnostic analysis routines.

Negative:

- Introduces heap allocation and memory residency overhead for each opened document held in server session state.
- Requires notebook handlers to perform translation passes to adapt cell structures into unified TextDocument instances.

## Alternatives

- Direct raw payload storage in session collections without an intermediary TextDocument abstraction (rejected)
  Rejected because: Bypassing a canonical document abstraction leads to fragmented synchronization logic, duplicated string processing, and uncoordinated diagnostic dispatch across notification endpoints.
  When valid: Valid only in minimal mock harness implementations where document synchronization and incremental diagnostics are explicitly out of scope.
- Independent document model hierarchies for plain text documents and notebook cell documents (rejected)
  Rejected because: Introducing disjoint abstractions fragments downstream language intelligence services and requires redundant diagnostic pipelines for notebook workflows.
  When valid: Valid when notebook cell structures possess divergent grammar models that cannot be represented through linear text document structures.

## Risks

- Elevated memory consumption resulting from holding multiple TextDocument instances in session storage across large workspaces.
  Mitigation: Evict document instances promptly upon receiving document close notifications and configure maximum retained buffer thresholds.
  Owner: Language Server Engineering Team
- Mismatched error classifications when bridging third-party protocol error codes with the internal server Result type.
  Mitigation: Enforce boundary mapping layers that translate external protocol error types into the internal server Result type.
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
- Ensure that incoming document open notifications register the resulting TextDocument directly with the active Session client abstraction.
- Normalize notebook cell representations into TextDocument representations before dispatching background diagnostics.

## Continuation Context

Verify commands:

- Discover and run the repository build validation routine to verify type adherence for all notification handlers using TextDocument and server Result.
- Discover and execute the automated test runner targeting notification endpoints to validate document registration and diagnostic publishing.

Accept when:

- All notification handlers compile cleanly while binding document lifecycles to the TextDocument abstraction and the standardized server Result return type.
- Test suites verifying document open notifications for text and notebook document structures pass without regression.

## Enforcement

- Verified by: Automated continuous integration type checking validating strict adherence to the TextDocument abstraction and server Result signatures across all notification handlers.
- Verified by: Peer code review ensuring that new notification routes delegate state persistence to the canonical session and document models.
- Violation handling: Rejection of pull requests that introduce raw document string manipulation or non-standard result types within notification handlers.
- Violation handling: Static analysis diagnostics flagging unauthorized error construction bypassing the standard server Result abstraction.
- Exception process: Architectural review submission documented in an issue tracker describing why a specialized document format cannot conform to the TextDocument abstraction.
