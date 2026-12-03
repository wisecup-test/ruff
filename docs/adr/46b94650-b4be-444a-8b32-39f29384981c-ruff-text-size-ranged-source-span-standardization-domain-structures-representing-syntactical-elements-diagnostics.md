---
version: 2
name: 46b94650-b4be-444a-8b32-39f29384981c-ruff-text-size-ranged-source-span-standardization-domain-structures-representing-syntactical-elements-diagnostics
description: "ruff_text_size::Ranged Source Span Standardization: Domain Structures Representing Syntactical Elements Diagnostics"
metadata:
  actual:
    adr_id: 46b94650-b4be-444a-8b32-39f29384981c
    status: accepted
    candidate_group_id: ed76fb0a-bd3d-4133-8b5e-5487be48f6d8
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# ruff_text_size::Ranged Source Span Standardization: Domain Structures Representing Syntactical Elements Diagnostics

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/**`

## Context

- The language server implementation requires consistent, error-free tracking of source code positions across multiple concurrent operations including completion, diagnostics, and code actions.
- Discrepancies between byte offsets, character indices, and one-indexed or zero-indexed lines frequently cause off-by-one errors and invalid source text modifications.
- The ruff_text_size library provides specialized text range primitives and the ruff_text_size::Ranged trait to unify position handling across static analysis components.

## Problem Statement

Language server request handling and diagnostic reporting require precise coordinate calculations across source text files. Ad-hoc representation of offsets through primitive integers or mismatched range structures creates subtle indexing defects, complicates diagnostic span calculations, and introduces inconsistencies between diagnostic reporting and code action replacements.

## Decision

- **R-46B94650-001** MUST: Domain structures representing syntactical elements, diagnostics, and code modifications MUST implement ruff_text_size::Ranged rather than maintaining ad-hoc integer offset pairs.

## Policy Block

In scope:

- Language server API request handlers, diagnostics reporting, and code action services.
- Data structures representing source code spans, text selections, and modification ranges.

Out of scope:

- External protocol serialization boundaries where client-defined position data formats are strictly required.
- Non-textual server configuration and lifecycle management handlers.

Exceptions:

- **EXC-20-001** Integrating with external protocol types that require direct zero-indexed line and character pairs at the transport boundary.
  Approval: Architecture review by the server module owners.
  Documentation: Explicit inline documentation detailing the conversion between external protocol coordinates and internal ranged representations.

## Rationale

- Adopting ruff_text_size::Ranged across all server request modules provides compile-time guarantees that range queries operate uniformly on every AST node, diagnostic item, and code action edit.
- Centralizing text range operations on ruff_text_size minimizes manual offset arithmetic, preventing off-by-one regressions during position conversions.
- The trait-based approach permits diverse domain types such as diagnostics, edits, and file selections to share identical range extraction interfaces.

## Consequences

Positive:

- Unified text range abstraction across completion, diagnostics, and code action endpoints.
- Compile-time enforcement of valid text range extraction across distinct AST and diagnostic types.
- Seamless interoperability between server API handlers and core compiler diagnostic utilities.

Negative:

- Tighter coupling of server endpoint implementations to the ruff_text_size library.
- Requires conversion overhead at the boundary where external protocol positions meet internal ranged structures.

## Alternatives

- Primitive integer tuple representation for start and end offsets (rejected)
  Rejected because: Primitive tuples lack type safety, do not enforce text invariant validation, and frequently lead to swapped offset pairs and calculation bugs.
  When valid: Low-level serialization formats or minimal embedded environments where custom trait abstractions are unsupported.
- Standard library Range struct without text-specific trait abstraction (rejected)
  Rejected because: Standard library range structs do not provide source-specific indexing invariants, text size bounds checking, or a shared trait across heterogeneous domain entities.
  When valid: General iterator operations unrelated to source text indexing.

## Risks

- Incompatible updates or breaking changes in upstream text sizing traits could propagate across multiple server endpoints.
  Mitigation: Pin dependencies via the project lock artifact and isolate external protocol conversions through dedicated adaptation layers.
  Owner: Server Architecture Team
- Performance overhead from redundant range conversions when handling high-frequency completion or diagnostics requests.
  Mitigation: Retain lightweight copy semantics for text size types and verify critical request latency via automated performance benchmarks.
  Owner: Language Server Performance Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure all new server request handlers derive text positions through the ruff_text_size::Ranged trait rather than computing offsets manually.
- Maintain boundary conversion utilities to translate incoming client coordinates into internal ranged structures immediately upon request ingress.

## Continuation Context

Verify commands:

- ${PROJECT_TEST_RUNNER:-test} --package ${SERVER_PACKAGE_NAME:-server}
- ${PROJECT_LINTER:-lint} --check ${SERVER_SOURCE_DIR:-server}

Accept when:

- All server endpoint tests pass without range out-of-bounds panics or coordinate offset calculation discrepancies.
- Type checking verifies that all domain structures representing source code spans implement ruff_text_size::Ranged.

## Enforcement

- Verified by: Static analysis and type checking during continuous integration pipeline execution.
- Verified by: Mandatory architectural peer review on all modifications touching server API endpoints and source range abstractions.
- Violation handling: Pull requests introducing raw primitive offset calculations or bypassing ruff_text_size::Ranged must be blocked until refactored.
- Exception process: Exceptions must be documented in code with an explicit rationale and approved by server module maintainers.
