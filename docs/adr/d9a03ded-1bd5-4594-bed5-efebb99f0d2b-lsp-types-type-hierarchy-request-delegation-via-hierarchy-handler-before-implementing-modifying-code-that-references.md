---
version: 2
name: d9a03ded-1bd5-4594-bed5-efebb99f0d2b-lsp-types-type-hierarchy-request-delegation-via-hierarchy-handler-before-implementing-modifying-code-that-references
description: "lsp_types Type Hierarchy Request Delegation via hierarchy_handler: Before Implementing Modifying Code That References"
metadata:
  actual:
    adr_id: d9a03ded-1bd5-4594-bed5-efebb99f0d2b
    status: accepted
    candidate_group_id: e4538974-5913-491e-8748-c5d5723206b6
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# lsp_types Type Hierarchy Request Delegation via hierarchy_handler: Before Implementing Modifying Code That References

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/requests/**`

## Context

- The language server implements type hierarchy navigation across subtype and supertype dimensions.
- External protocol compliance requires adhering to standard request structures defined in lsp_types.
- Directional hierarchy queries share structural retrieval semantics across the project session state.

## Problem Statement

Handling directional type hierarchy queries without a unified delegation contract risks diverging traversal logic and state synchronization between subtype and supertype operations. The server requires a standardized integration pattern that maps protocol-level request payloads from lsp_types directly into a common hierarchy handler backed by immutable session snapshots.

## Decision

- **R-D9A03DED-001** MUST: Before implementing or modifying code that references external library types, the consumer MUST inspect the project dependency manifest and resolved lock artifact to verify the exact locked version of lsp_types and its public API contract.

## Policy Block

In scope:

- Language server request modules implementing type hierarchy navigation queries
- Handlers consuming lsp_types type hierarchy request structures

Out of scope:

- Non-hierarchy language server request handlers
- Internal type inference operations unrelated to protocol request dispatch

## Rationale

- Consolidating subtype and supertype query execution within hierarchy_handler eliminates duplicate hierarchy traversal logic.
- Using lsp_types request types ensures strict conformance to the language server protocol specification without intermediate serialization layers.
- Threading SessionSnapshot and Client guarantees that hierarchy operations evaluate against consistent, snapshot-isolated state.

## Consequences

Positive:

- Type hierarchy queries adhere to uniform protocol schema validation across both navigation directions.
- Session state isolation remains guaranteed via SessionSnapshot.
- Centralized hierarchy logic within hierarchy_handler reduces maintenance overhead for traversal algorithms.

Negative:

- Request handlers depend directly on the specific signatures and abstractions exposed by hierarchy_handler.
- Changes in upstream protocol types require coordinated updates across both request bindings and the shared handler.

## Alternatives

- Implement independent hierarchy traversal logic inside each individual request module (rejected)
  Rejected because: Duplicates graph traversal routines and increases the risk of inconsistent resolution behavior between supertype and subtype queries.
  When valid: When traversal semantics between supertypes and subtypes diverge completely and cannot share common state models.
- Define custom internal request structs instead of binding directly to lsp_types (rejected)
  Rejected because: Introduces unnecessary type conversion layers when lsp_types already provides strongly typed request definitions.
  When valid: When protocol specifications must be fully decoupled from internal representations across an anti-corruption layer.

## Risks

- Upstream changes in external protocol library signatures may break handler delegation contracts.
  Mitigation: Verify locked dependency specifications against project manifests and validate API signatures prior to library upgrades.
  Owner: engineering team
- High computational complexity during deep hierarchy traversal could impact request responsiveness.
  Mitigation: Enforce query bounds and leverage snapshot caching within hierarchy_handler.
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
- Ensure all type hierarchy request definitions accept SessionSnapshot and Client references when invoking hierarchy_handler.
- Maintain bidirectional parity between subtype and supertype response shaping when returning protocol structures.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and type verification tasks to confirm type conformance for lsp_types handlers.
- Discover and execute test suites covering language server type hierarchy requests to validate subtype and supertype resolution.

Accept when:

- Type hierarchy request handlers compile without errors against the locked external protocol library.
- Automated tests for subtype and supertype hierarchy requests pass across all test cases.

## Enforcement

- Verified by: Automated continuous integration checks validating static types and running language server test suites.
- Verified by: Peer code review verifying that new type hierarchy requests route through hierarchy_handler.
- Violation handling: Pull requests bypassing hierarchy_handler or deviating from lsp_types request definitions are blocked during review.
- Exception process: Exceptions require approval from server architecture maintainers with documented justification for custom traversal logic.
