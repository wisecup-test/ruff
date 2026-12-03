---
version: 2
name: c8895433-4c7f-4f73-889e-f731f46fb02d-adoption-of-ruff-source-file-oneindexed-for-source-coordinate-representation-developers-discover-project-dependency-manifest-lock
description: "Adoption of ruff_source_file::OneIndexed for Source Coordinate Representation: Developers Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: c8895433-4c7f-4f73-889e-f731f46fb02d
    status: accepted
    candidate_group_id: 35c99a11-6ad4-4dba-9cd6-20f80b8aa723
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/server/api/**
---

# Adoption of ruff_source_file::OneIndexed for Source Coordinate Representation: Developers Discover Project Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/document/**`
- `src/server/api/**`

## Context

- Source code analysis, editor protocols, and notebook documents must compute and transmit line and column coordinates across different subsystem boundaries.
- Editor protocols commonly adhere to zero-based index representations, while human-facing diagnostic reporting and source abstractions frequently operate on one-based index positions.
- Multiple server endpoints, document abstractions, and semantic analysis routines consistently consume ruff_source_file::OneIndexed to represent one-based source positions.

## Problem Statement

Handling source coordinates as unconstrained primitive integers across document modeling, completion requests, and semantic token calculations creates a high risk of off-by-one errors when translating between zero-based protocol representations and one-based source representations.

## Decision

- **R-C8895433-001** MUST: Developers MUST discover the project dependency manifest and lock artifact to resolve the exact locked version of the source coordinate library prior to implementing or modifying source position handling logic.

## Policy Block

In scope:

- Internal document abstractions, notebook cell indexing, and language server protocol request handlers calculating or converting one-based source coordinates.

Out of scope:

- Low-level byte-offset buffers and external protocol wire serialization layers requiring raw zero-based integers.

## Rationale

- Evidence across completion requests, semantic token generation, and notebook document models shows consistent reliance on ruff_source_file::OneIndexed for position tracking.
- Encapsulating one-based coordinates in a distinct type eliminates ambiguity between zero-indexed protocol specifications and one-indexed human diagnostics.
- Type-level differentiation prevents off-by-one arithmetic defects during refactoring and cross-module coordinate handoffs.

## Consequences

Positive:

- Compile-time type safety prevents accidental mixing of zero-indexed protocol values with one-indexed source coordinates.
- Clear architectural separation between internal position representations and wire-protocol formats across server features.
- Consistent coordinate modeling simplifies integration between notebook cell indexes and language server handlers.

Negative:

- Requires explicit wrapping and unwrapping conversions when crossing protocol boundaries.
- Introduces an internal dependency on the source file module across language server request handling crates.

## Alternatives

- Use primitive integer types for all coordinate tracking (rejected)
  Rejected because: Primitive integer types allow silent off-by-one errors when zero-based protocol offsets and one-based display positions are mixed.
  When valid: Only inside performance-critical micro-loops where wrapper types introduce measurable allocation or translation penalties.
- Define an ad-hoc local coordinate wrapper type within each crate (rejected)
  Rejected because: Redundant localized types hinder interoperability across server crates and duplicate conversion logic.
  When valid: When developing an isolated standalone utility crate with zero external workspace dependencies.

## Risks

- Developers may inadvertently bypass coordinate wrappers at boundary conversion layers.
  Mitigation: Enforce strict module boundaries requiring explicit conversion functions and type checks during code review and automated linting.
  Owner: engineering team
- Performance overhead from redundant conversions during high-throughput semantic token generation.
  Mitigation: Maintain inline zero-cost conversions and validate token serialization benchmarks.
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
- Isolate wire-protocol conversions to the outer request decoding and response encoding boundaries so internal handlers exclusively manipulate strongly-typed coordinates.
- Ensure notebook cell position mappings instantiate coordinate wrapper types during initial document indexing.

## Continuation Context

Verify commands:

- Discover the project test runner from the workspace manifest and execute the test suite covering source file coordinates and language server handlers.
- Discover the workspace type checker and static analysis linters to verify absence of raw integer usage across internal coordinate boundaries.

Accept when:

- All unit and integration tests covering document indexing, completions, and semantic tokens execute cleanly.
- Workspace static analysis verifies that coordinate conversions occur exclusively at designated boundary layers.

## Enforcement

- Verified by: Automated workspace build and test execution in continuous integration.
- Verified by: Static analysis checks and peer code reviews for all boundary coordinate conversions.
- Violation handling: Pull requests introducing raw primitive integers for one-based source coordinates are rejected by automated checks or during peer review.
- Exception process: Exceptions require documented justification of performance-critical requirements and approval from the architecture team.
