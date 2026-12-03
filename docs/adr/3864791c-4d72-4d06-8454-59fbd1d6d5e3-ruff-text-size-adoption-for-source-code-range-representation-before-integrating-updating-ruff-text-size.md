---
version: 2
name: 3864791c-4d72-4d06-8454-59fbd1d6d5e3-ruff-text-size-adoption-for-source-code-range-representation-before-integrating-updating-ruff-text-size
description: "ruff_text_size Adoption for Source Code Range Representation: Before Integrating Updating Ruff Text Size"
metadata:
  actual:
    adr_id: 3864791c-4d72-4d06-8454-59fbd1d6d5e3
    status: accepted
    candidate_group_id: 84d63c19-1aec-479d-9a7a-add7c9c63c42
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# ruff_text_size Adoption for Source Code Range Representation: Before Integrating Updating Ruff Text Size

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_formatter`

Applies to:
- `src/**`

## Context

- Source code formatting elements and diagnostic engines require exact, type-safe tracking of source code text spans.
- Using disparate range types or primitive integer offsets introduces impedance mismatches and potential range boundary bugs across formatting and error reporting pipelines.
- The codebase uses ruff_text_size::TextRange across formatting builder structures and diagnostic types to standardize text range representations.

## Problem Statement

Representing source code ranges with primitive integer offsets or inconsistent localized struct types leads to boundary calculation errors, inverted range spans, and conversion friction across formatting builders and diagnostic reporting subsystems.

## Decision

- **R-3864791C-001** MUST: Before integrating or updating ruff_text_size, the developer MUST discover the project dependency manifest and repository lock artifact to verify the exact resolved version according to the mandatory lock-version grounding procedure.

## Policy Block

In scope:

- All formatting intermediate representation builders and syntax tree formatting utilities.
- All formatting error and diagnostic definitions that correlate with source code positions.

Out of scope:

- Internal low-level string buffer indices that do not map back to original source code positions.
- External serialization formats that mandate generic integer offsets.

## Rationale

- Adopting ruff_text_size::TextRange establishes a uniform type system abstraction across formatting intermediate representations and diagnostic contracts.
- Encapsulating text range arithmetic inside a dedicated domain type prevents common indexing mistakes such as inverted start and end offsets.
- A shared range abstraction ensures zero-cost interoperability between diagnostic error reporting and builder elements.

## Consequences

Positive:

- Establishes consistent type-safe source coordinates across intermediate format builders and diagnostic emitters.
- Prevents inverted range errors and span boundary inconsistencies at compile time.
- Facilitates interoperability across formatting AST constructs and error reporting structures.

Negative:

- Couples the formatting and diagnostic submodules to the ruff_text_size abstraction contract.
- Requires conversion overhead if interacting with external components that use different text coordinate representations.

## Alternatives

- Primitive integer byte-offset tuple representation (rejected)
  Rejected because: Primitive tuples lack type safety, permit invalid range invariants such as negative lengths or inverted boundaries, and create interface inconsistencies across compiler passes.
  When valid: Minimal standalone utilities with no dependency footprint and zero interoperability requirements with the wider formatting pipeline.
- Custom local range structs declared independently per module (rejected)
  Rejected because: Local representations prevent seamless interoperability between diagnostic reporting and intermediate formatting representations, requiring manual conversions at every boundary.
  When valid: Prototyping an isolated module where external workspace dependencies cannot be linked.

## Risks

- Upstream changes in the range library API could require updates across builder and diagnostic signatures.
  Mitigation: Rely on the verified repository lock file and pin dependency ranges in the project manifest.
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
- Inspect public constructors and diagnostic definitions to ensure range arguments accept ruff_text_size::TextRange directly rather than converting from intermediate representations.
- Derive necessary range manipulation methods from ruff_text_size rather than reimplementing offset arithmetic locally.

## Continuation Context

Verify commands:

- Discover and execute the project verification script to ensure all range types compile without errors.
- Discover and run repository unit test suites to confirm builder and diagnostic range calculations pass.

Accept when:

- All builder constructs and diagnostic structures uniformly represent source code ranges using ruff_text_size::TextRange rather than primitive byte offsets.
- Automated static verification and compiler checks pass without type mismatch errors across source range interfaces.
- The resolved version of ruff_text_size matches the recorded repository lock artifact.

## Enforcement

- Verified by: Automated compiler type checking and repository test suites.
- Verified by: Peer code review verifying adherence to canonical range types on public interfaces.
- Violation handling: Flag PRs introducing raw integer span boundaries or custom range types on public builder and diagnostic contracts.
- Violation handling: Require refactoring to adopt ruff_text_size::TextRange prior to merging.
- Exception process: Propose an architectural exception through an architectural review issue outlining why the unified range type is inapplicable.
- Exception process: Obtain explicit approval from the core engine maintainers before introducing alternative range definitions.
