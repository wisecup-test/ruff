---
version: 2
name: a3baa9f8-0d6e-400d-ab78-b709dd7c0716-adoption-of-std-num-nonzerou32-for-formatter-identifier-representation-before-implementing-any-dependency-linked-components
description: "Adoption of std::num::NonZeroU32 for Formatter Identifier Representation: Before Implementing Any Dependency Linked Components"
metadata:
  actual:
    adr_id: a3baa9f8-0d6e-400d-ab78-b709dd7c0716
    status: accepted
    candidate_group_id: 7fae10cf-c7e3-4ce6-bdab-cab45dac79fe
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# Adoption of std::num::NonZeroU32 for Formatter Identifier Representation: Before Implementing Any Dependency Linked Components

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_formatter`

Applies to:
- `src/**`

## Context

- Formatting syntax trees and document representations generate numerous structural identifiers and group references that persist throughout formatting passes.
- Representing identifiers with raw primitive integer types permits unintentional zero-initialization and incurs memory layout penalties when wrapped in optional structures.
- Static analysis reveals recurring usage of std::num::NonZeroU32 across formatting elements and identifier definitions to enforce non-zero invariants at the type boundary.
- Standardizing identifier types ensures consistent memory layout optimizations and prevents invalid identifier states across formatting abstractions.

## Problem Statement

Using primitive integer types for identifier representations risks zero-value instantiation and increases structural memory overhead because optional wrappers require separate discriminant bytes. The formatting engine requires a standardized identifier pattern that structurally guarantees non-zero validity and optimizes layout compactness across internal data structures.

## Decision

- **R-A3BAA9F8-001** MUST: Before implementing any dependency-linked components, developers MUST inspect the repository lock artifact to verify the active language toolchain and module definitions.

## Policy Block

In scope:

- Internal identifier types, format element tags, and group IDs within formatting engine data structures.
- Data structures requiring compact optional representation where zero is not a valid semantic state.

Out of scope:

- Numeric counter fields and offsets where zero is a semantically valid value.
- General text buffer indices and column widths that allow zero values.

Exceptions:

- **EXC-20-001** External serialization interfaces require raw numeric primitive serialization where non-zero guarantees are enforced externally.
  Approval: Architecture Review Team
  Documentation: Document exception in the serialization interface specification.

## Rationale

- Adopting std::num::NonZeroU32 replaces runtime guard assertions with compile-time type-level invariants that preclude zero-state identifiers.
- Utilizing std::num::NonZeroU32 enables compiler niche optimization, ensuring that Option wrappers consume zero additional memory bytes.
- Static evidence demonstrates consistent adoption in group identifier models and format element abstractions across the formatting engine.

## Consequences

Positive:

- Eliminates runtime zero-validation checks across format tree evaluation routines.
- Optimizes memory layout by reducing optional identifier storage footprint through compiler niche utilization.
- Enforces domain boundaries where unassigned or invalid identifier states must be explicitly represented via Option.

Negative:

- Requires explicit handling and fallible construction when converting from raw primitive integer values.
- Introduces minor syntactic verbosity when accessing the underlying numeric value for display or indexing.

## Alternatives

- Standard primitive u32 with reserved sentinel value zero (rejected)
  Rejected because: Relies on manual runtime checks, permits accidental unvalidated state generation, and increases Option wrapper memory footprint.
  When valid: Valid when interacting with legacy binary protocols that require raw primitive structs without custom type wrappers.
- Custom non-zero wrapper struct with manual niche attributes (rejected)
  Rejected because: Reinvents standard library functionality already provided and optimized by std::num::NonZeroU32.
  When valid: Valid only if specialized niche attributes or niche representations beyond zero are mandatory.

## Risks

- Fallible constructor conversions from primitive integers may result in unhandled panic if unwrap is invoked directly.
  Mitigation: Enforce strict use of checked conversion methods and boundary validation through linter rules.
  Owner: engineering team
- Incompatibility with external serialization libraries expecting direct primitive integer types.
  Mitigation: Provide dedicated serializer and deserializer adaptors that convert between non-zero wrapper types and primitive integers.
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
- Construct new identifier instances through checked non-zero initialization functions at ingestion boundaries, propagating errors when zero is encountered.
- Derive standard domain traits including equality, ordering, and hashing on custom identifier wrappers to ensure seamless integration with collection keys.

## Continuation Context

Verify commands:

- Discover and execute the project's static analysis test suite to verify that identifier types conform to non-zero requirements.
- Discover and run the project's layout and memory assertion test cases to confirm niche optimization in optional identifier structs.

Accept when:

- All internal format group and element identifier structs wrap std::num::NonZeroU32 and pass compile-time type verification.
- Test suites validating memory layouts confirm that Option-wrapped identifier types occupy the same memory footprint as raw primitive integers.
- No raw integer primitives are used with manual zero sentinels for group or element identifiers.

## Enforcement

- Verified by: Continuous integration test passes and static analysis linter rules.
- Verified by: Peer code review verification during pull request reviews.
- Violation handling: Pull requests introducing raw primitive integers for identifier states will be blocked until refactored to use std::num::NonZeroU32.
- Violation handling: Automated linter failures on manual zero-sentinel checks in formatting data structures.
- Exception process: Submit an architectural review request detailing the technical constraint requiring raw integer primitives along with profiling evidence.
