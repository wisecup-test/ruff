---
version: 2
name: 4a3f44ac-350d-4bb2-b4d6-ba429b955837-adoption-of-lsp-types-for-call-hierarchy-protocol-requests-hierarchy-response-transformations-route-item-normalization
description: "Adoption of lsp_types for Call Hierarchy Protocol Requests: Hierarchy Response Transformations Route Item Normalization"
metadata:
  actual:
    adr_id: 4a3f44ac-350d-4bb2-b4d6-ba429b955837
    status: accepted
    candidate_group_id: 165f2a5b-e15b-45d6-aa41-e78c7f780573
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# Adoption of lsp_types for Call Hierarchy Protocol Requests: Hierarchy Response Transformations Route Item Normalization

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/requests/**`

## Context

- The language server implementation exposes call hierarchy features enabling incoming and outgoing call navigation across codebases.
- Protocol interoperability requires strict adherence to standardized data structures defined for incoming and outgoing call hierarchy exchanges.
- Internal compiler and symbol analysis models differ from client-facing protocol representations, requiring a clear boundary between internal session states and external request-response types.

## Problem Statement

Implementing language server call hierarchy requests without a unified schema binding creates divergence risks across incoming and outgoing hierarchy endpoints. Direct coupling between internal symbol resolution representations and external protocol definitions leads to fragile serialization code and inconsistent client behavior. A standardized approach is required to handle call hierarchy requests using established protocol type definitions while isolating internal session state.

## Decision

- **R-4A3F44AC-001** MUST: Hierarchy response transformations MUST route item normalization through crate::server::api::requests::prepare_call_hierarchy::convert_to_lsp_item rather than constructing raw protocol hierarchy items ad hoc.

## Policy Block

In scope:

- Implementation of incoming and outgoing call hierarchy request handlers in server API modules.
- Transformations converting internal call hierarchy items to protocol responses.

Out of scope:

- Internal semantic graph construction and index queries executed prior to protocol dispatch.
- Non-LSP internal communication channels and debugging diagnostics.

## Rationale

- Binding request handling directly to lsp_types::CallHierarchyIncomingCallsRequest and lsp_types::CallHierarchyOutgoingCallsRequest ensures conformity with Language Server Protocol specifications.
- Delegating protocol item mapping to convert_to_lsp_item eliminates duplicate serialization logic across incoming and outgoing traversal handlers.
- Enforcing state access through SessionSnapshot ensures read consistency across asynchronous hierarchy resolution steps.

## Consequences

Positive:

- Guarantees specification compliance for incoming and outgoing call hierarchy protocol payloads.
- Centralizes protocol item conversion, preventing discrepancies between incoming and outgoing call item structures.
- Maintains thread-safe and snapshot-isolated read access to workspace session state.

Negative:

- Introduces direct compile-time coupling to external protocol schema updates and type signatures.
- Requires translation overhead when converting internal symbol models into protocol-compliant structures.

## Alternatives

- Handcrafted internal structs for call hierarchy request and response serialization (rejected)
  Rejected because: Increases maintenance overhead and introduces synchronization drift with evolving Language Server Protocol specifications.
  When valid: Valid only in standalone environments where external protocol libraries cannot be imported.
- Direct exposure of compiler internal symbol graphs across client communication boundaries (rejected)
  Rejected because: Leaks private compiler abstractions to external consumers and couples client contracts to internal AST refactoring.
  When valid: Valid in internal diagnostic and debugging utilities that bypass standard client-server protocols.

## Risks

- Upstream protocol specification breaking changes in lsp_types requiring coordinated handler refactoring.
  Mitigation: Isolate external types at request handler boundaries and verify lock resolution before dependency upgrades.
  Owner: Server Engineering Team
- Performance degradation during large-scale recursive hierarchy traversal across session snapshots.
  Mitigation: Enforce lazy evaluation and depth limits during call graph querying before executing convert_to_lsp_item.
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
- Handlers for incoming and outgoing call hierarchy requests must extract session snapshots before executing symbol lookups to prevent torn state.
- Item conversion must remain uniform by passing resolved call items through the prepare_call_hierarchy conversion utility before populating protocol responses.

## Continuation Context

Verify commands:

- Discover and execute the project test runner to validate request handler integration tests covering incoming and outgoing call hierarchies.
- Discover and execute the project static analyzer to enforce type checking and linting rules across server request modules.
- Discover and run the project build script to ensure schema compatibility across all protocol bindings.

Accept when:

- All unit and integration tests covering incoming and outgoing call hierarchy request handlers pass without errors.
- Static type checking and compiler verification succeed with zero warnings or errors across server request modules.
- Call hierarchy responses successfully validate against protocol schema specifications.

## Enforcement

- Verified by: Continuous integration pipelines executing compilation and test suites for server modules.
- Verified by: Pull request code reviews verifying adherence to protocol request types and snapshot access patterns.
- Violation handling: Pull requests bypassing lsp_types request structures or snapshot access must be blocked from merging until corrected.
- Violation handling: Static analysis or compiler errors caused by improper item conversions result in immediate build failures.
- Exception process: Exceptions for custom non-standard protocol extensions must be documented and approved by the architecture review team.
