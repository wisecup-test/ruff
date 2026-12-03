---
version: 2
name: d08a13e8-b359-40df-8c6b-9b57c9f7dd9f-adoption-of-std-borrow-cow-for-request-handling-handlers-instantiate-cow-borrowed-unmodified-references
description: "Adoption of std::borrow::Cow for Request Handling: Handlers Instantiate Cow Borrowed Unmodified References"
metadata:
  actual:
    adr_id: d08a13e8-b359-40df-8c6b-9b57c9f7dd9f
    status: accepted
    candidate_group_id: dac40dcd-2992-4d5e-a7e2-a317bd30ade3
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/requests/**
---

# Adoption of std::borrow::Cow for Request Handling: Handlers Instantiate Cow Borrowed Unmodified References

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/requests/**`

## Context

- Server request handlers process incoming client queries by accessing document snapshots and querying project databases.
- Frequent request execution on active documents creates high memory allocation pressure when request handlers clone text data or intermediate structures unconditionally.
- The codebase coordinates request processing across language server API endpoints by using the clone-on-write abstraction std::borrow::Cow to manage data ownership.
- By coupling DocumentSnapshot inspection with std::borrow::Cow, handlers borrow immutable data directly from database storage or document snapshots and allocate owned memory only when modification or synthesized response structures are required.

## Problem Statement

Unconditional allocation and cloning of text buffers and symbol metadata across language server protocol request handlers degrade responsiveness and increase memory churn during high-frequency editor interactions. The server architecture requires a uniform data ownership strategy that allows handlers to reference existing document snapshots and database state immutably while still accommodating operations that produce synthesized or transformed responses.

## Decision

- **R-D08A13E8-001** SHOULD: Handlers SHOULD instantiate Cow::Borrowed for unmodified references and transition to Cow::Owned only when text mutation, normalization, or ownership transfer to downstream response structures is required.

## Policy Block

In scope:

- All language server API request handler modules interacting with document snapshots and project databases.
- Intermediate data transformations where source text can remain unmutated for query responses.

Out of scope:

- Operations where protocol serialization structures mandate complete ownership transfer and cannot accommodate lifetime parameters.
- Internal database storage layers that maintain persistent owned state.

Exceptions:

- **EXC-20-001** Protocol types explicitly prohibit lifetime parameters and require owned representations.
  Approval: Architecture review approval
  Documentation: Inline rationale documenting why lifetime encapsulation via std::borrow::Cow is impossible.

## Rationale

- Static analysis across 11 request handler modules confirms consistent adoption of std::borrow::Cow for handling document snapshot data and project database query results.
- Using std::borrow::Cow enables zero-copy execution paths for read-dominated request handling while preserving a safe fallback to heap allocation when data mutation or reformatting occurs.
- Standardizing on clone-on-write semantics prevents unnecessary heap allocations during interactive query processing such as hover, navigation, and semantic token requests.

## Consequences

Positive:

- Reduces heap allocations across high-frequency request handling paths by borrowing directly from existing document buffers.
- Decouples read-only query execution from data ownership requirements, lowering memory overhead during editor navigation.
- Provides a uniform ownership contract across API request handlers interacting with project databases and document snapshots.

Negative:

- Increases signature complexity by introducing lifetime annotations or Cow wrappers across request handling functions.
- Requires developers to account for borrow lifetimes and conversion semantics when handling response payloads.

## Alternatives

- Unconditional ownership transfer using standard owned collections and strings (rejected)
  Rejected because: Causes redundant heap allocations and memory churn on every request, degrading latency for read-only operations.
  When valid: When every downstream consumer requires owned values and lifetime management overhead outweighs allocation costs.
- Strict borrowed references throughout all request handler pipelines (rejected)
  Rejected because: Prevents handlers from returning synthesized, escaped, or normalized strings without awkward lifetime coupling to temporary caller allocations.
  When valid: When all data strictly mirrors internal document snapshot buffers with zero post-processing or mutation.

## Risks

- Developers may inadvertently trigger clones by invoking into_owned or to_mut prematurely on Cow instances.
  Mitigation: Establish linting rules and pull request review checks that enforce borrowing conventions across request endpoints.
  Owner: Engineering Team
- Complex lifetime relationships between DocumentSnapshot and Cow wrappers may lead to borrow checker contention.
  Mitigation: Encapsulate snapshot access through standardized session helper interfaces that manage lifetime boundaries cleanly.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When constructing response data from document snapshots, evaluate whether the target representation can reference existing slice boundaries before creating owned representations.
- Ensure helper utility methods accept Cow parameters to avoid forcing callers into unnecessary cloning prior to function invocation.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting scripts to verify compliance with memory borrowing patterns.
- Discover and execute the test suite covering server request handlers to ensure zero regressions in response formatting.

Accept when:

- Static analysis and test verification suites complete with zero warnings or errors.
- All modified request handlers return std::borrow::Cow without unnecessary allocations for read operations.

## Enforcement

- Verified by: Automated continuous integration checks executing repository test and verification tasks.
- Verified by: Peer code review verifying that request handlers prioritize borrowed data before allocating owned instances.
- Violation handling: Pull requests introducing unconditional allocations where std::borrow::Cow is applicable will be blocked during review.
- Exception process: Exceptions must be documented in code comments explaining why lifetime constraints or third-party serialization boundaries necessitate owned data structures.
