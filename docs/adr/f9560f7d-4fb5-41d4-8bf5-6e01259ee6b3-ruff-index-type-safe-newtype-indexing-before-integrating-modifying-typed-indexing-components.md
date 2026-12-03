---
version: 2
name: f9560f7d-4fb5-41d4-8bf5-6e01259ee6b3-ruff-index-type-safe-newtype-indexing-before-integrating-modifying-typed-indexing-components
description: "ruff_index Type-Safe Newtype Indexing: Before Integrating Modifying Typed Indexing Components"
metadata:
  actual:
    adr_id: f9560f7d-4fb5-41d4-8bf5-6e01259ee6b3
    status: accepted
    candidate_group_id: a676f00c-6e4f-46d6-9529-912adf197239
    evidence:
      source: deep
  scope:
    root: crates/ruff_index
    paths:
      - src/**
---

# ruff_index Type-Safe Newtype Indexing: Before Integrating Modifying Typed Indexing Components

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_index`

Applies to:
- `src/**`

## Context

- The codebase models complex domain structures where entities are stored in contiguous sequences and referenced across multiple passes.
- Using raw primitive integers for multiple distinct entity indices introduces risks of accidental index substitution and out-of-bounds indexing errors.
- The ruff_index module establishes strongly typed index wrappers and specialized vector collections to enforce identity separation at compile time.
- Memory footprint constraints necessitate that index representations support niche-filling optimizations when wrapped in optional types.

## Problem Statement

Using unstructured primitive integers for indexing contiguous collections allows unintended substitution between distinct domain entity references, leading to silent logical errors and boundary violations. Additionally, standard primitive collections fail to enforce type-level associations between specific collection instances and their designated index keys while risking memory overhead in optional wrapper types.

## Decision

- **R-F9560F7D-001** MUST: Before integrating or modifying typed indexing components, engineers MUST discover the workspace lock file and resolve the exact locked version of all relevant crates.

## Policy Block

In scope:

- Domain models and compilation structures requiring index-based lookup, contiguous storage, and cross-reference validation
- Type-safe key definitions for domain-specific collections and vectors

Out of scope:

- Generic sequential collections where elements have no distinct domain identity or specialized key type
- External protocol serialization boundaries where raw numeric formats are strictly mandated

## Rationale

- Strongly typed indices created via newtype_index eliminate cross-domain index confusion by turning key mismatch bugs into compile-time type errors.
- Specialized collections such as IndexVec, IndexSlice, and FrozenIndexVec guarantee that indexing operations only accept matching Idx keys.
- Niche-filling optimizations ensure that wrapping strongly typed indices in optional types incurs zero memory overhead, supporting efficient representation of sparse references.

## Consequences

Positive:

- Compile-time prevention of accidental index substitution across distinct domain types.
- Deterministic memory footprint with niche optimization for optional identifier structures.
- Explicit separation between mutable growth phases and immutable access phases through specialized collection types.

Negative:

- Boilerplate required to define dedicated newtype wrappers for each distinct index category.
- Explicit type conversions needed when interacting with external interfaces that expect primitive integers.

## Alternatives

- Standard primitive integer indexing with raw vector collections (rejected)
  Rejected because: Allows cross-indexing bugs between unrelated domain entities without compile-time validation.
  When valid: Small standalone utility scripts where domain entity types do not cross boundaries.
- Hash-map based identifier lookups (rejected)
  Rejected because: Introduces hashing overhead, pointer indirection, and higher memory consumption compared to contiguous dense array indexing.
  When valid: Sparse domains with non-contiguous identifier spaces.

## Risks

- Max value overflow panics if index counts exceed the underlying integer bounds.
  Mitigation: Enforce upper limit bounds assertions during conversions from larger integer types.
  Owner: engineering team
- Conversion friction when interfacing with external libraries requiring primitive integer slices.
  Mitigation: Provide explicit raw slice and conversion helpers on collection types.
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
- When declaring new domain indices, apply the newtype_index attribute macro to struct definitions and derive required comparison and ordering traits.
- Use static assertions to verify that size equivalence holds between the typed index and its optional wrapper.
- Pair each newtype index with IndexVec for mutable accumulation and transition to FrozenIndexVec when constructing immutable artifacts.

## Continuation Context

Verify commands:

- echo "Discover workspace build configuration and execute unit test suites for typed indexing modules"
- echo "Inspect static assertion tests to confirm memory layout and niche optimization requirements pass"

Accept when:

- All unit tests for typed index creation, bounds checking, and collection indexing pass successfully.
- Static assertions verifying size equivalence of optional typed index representations pass without error.
- Type checks prevent invalid cross-index assignments at compilation.

## Enforcement

- Verified by: Continuous integration test execution and static assertion checks.
- Verified by: Code reviews validating that domain models do not use raw primitive integers for entity indexing.
- Violation handling: Pull requests containing raw integer indices for domain entities will be rejected during code review.
- Violation handling: Build failures caused by type mismatches or violated static assertions block integration.
- Exception process: Exceptions for external boundary translation layers require review and approval by domain architecture leads.
