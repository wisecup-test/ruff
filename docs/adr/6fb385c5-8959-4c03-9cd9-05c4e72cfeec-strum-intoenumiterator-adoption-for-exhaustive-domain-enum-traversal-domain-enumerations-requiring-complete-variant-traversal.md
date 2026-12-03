---
version: 2
name: 6fb385c5-8959-4c03-9cd9-05c4e72cfeec-strum-intoenumiterator-adoption-for-exhaustive-domain-enum-traversal-domain-enumerations-requiring-complete-variant-traversal
description: "Strum IntoEnumIterator Adoption for Exhaustive Domain Enum Traversal: Domain Enumerations Requiring Complete Variant Traversal"
metadata:
  actual:
    adr_id: 6fb385c5-8959-4c03-9cd9-05c4e72cfeec
    status: accepted
    candidate_group_id: 5cf72173-2ad8-4675-b7fe-2449550a2d34
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Strum IntoEnumIterator Adoption for Exhaustive Domain Enum Traversal: Domain Enumerations Requiring Complete Variant Traversal

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- The codebase defines multiple domain enumerations representing rule identifiers, rule selectors, configuration settings, and redirect targets.
- Components such as registry indexes, rule sets, redirect verifiers, and test suites require exhaustive traversal over all defined enum variants.
- Manual maintenance of variant arrays or slices across disjoint subsystems is prone to omission and synchronization drift.
- The strum library provides compile-time derive macros and traits to automate iterable enumeration generation.

## Problem Statement

Domain models such as rule identifiers and configuration flags require exhaustive variant enumeration across multiple subsystems, including rule validation, redirect collision checking, and test fixtures. Relying on manually maintained variant collections causes maintenance friction and defects when new variants are introduced, necessitating an automated, compile-time approach to enum iteration.

## Decision

- **R-6FB385C5-001** MUST: Domain enumerations requiring complete variant traversal or set instantiation MUST implement iteration through strum EnumIter and strum IntoEnumIterator rather than maintaining manual variant slices.

## Policy Block

In scope:

- All domain enumerations requiring complete variant enumeration, set instantiation, or exhaustive validation across the codebase.
- Test suites requiring verification across all defined enumeration variants.

Out of scope:

- Single-variant sentinel enums or non-exhaustive enums where variant iteration is semantically undefined.
- External third-party enums whose definitions cannot be decorated with derive macros.

## Rationale

- Adopting strum IntoEnumIterator and EnumIter eliminates repetitive manual variant slice definitions and guarantees complete coverage across domain enums.
- Evidence across six core files demonstrates consistent use of IntoEnumIterator for registry population, conflict detection, and test coverage.
- Compile-time macro derivation ensures synchronization between variant declarations and iterable sequences without runtime reflection overhead.

## Consequences

Positive:

- Eliminates error-prone manual variant lists across registries, selectors, and test suites.
- Guarantees exhaustive iteration coverage when new enum variants are introduced into domain models.
- Provides idiomatic iterator interfaces compatible with standard collection collectors and set builders.

Negative:

- Introduces a compile-time dependency on external procedural macro expansion.
- Repeated iterator instantiation on large enums in hot execution loops can cause performance degradation if not cached or converted to fixed lookup structures.

## Alternatives

- Manual variant slices and constant arrays (rejected)
  Rejected because: Manually maintained arrays require continuous synchronization when variants are added or removed, creating high risk of stale registries and incomplete test coverage.
  When valid: Valid in minimal environments where external dependencies are strictly prohibited or procedural macro compilation is unavailable.
- Custom internal derive procedural macros (rejected)
  Rejected because: Building and maintaining internal procedural macros duplicates functionality provided by strum and increases internal codebase maintenance burden.
  When valid: Valid when domain-specific variant metadata must be injected directly into generated iterators during macro expansion.

## Risks

- Iterating over large enums in performance-critical execution loops could introduce iterator construction overhead.
  Mitigation: Pre-collect variants into dedicated lookup sets or bitmasks during initialization rather than repeatedly creating iterators in hot execution paths.
  Owner: engineering team
- External dependency updates could introduce breaking macro changes or compilation regressions.
  Mitigation: Follow the lock-version grounding policy and verify dependency resolution artifacts before upgrading strum dependencies.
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
- When adding new variants to an enumeration deriving strum EnumIter, verify that downstream collection algorithms and exhaustive match guards handle the expanded variant set without manual registration.
- Ensure enum variants representing deprecated or removed items maintain appropriate classification metadata so iterator consumers can filter them appropriately during runtime dispatch.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution utility from the repository configuration, and run test suites covering enum iteration and rule registry integrity.
- Discover and run static analysis or compilation checks to verify all enum derivations compile without missing trait errors.

Accept when:

- All unit and integration tests exercising enum iteration via strum IntoEnumIterator execute with zero failures.
- Enum variant additions automatically populate iterable collections without manual array modifications.

## Enforcement

- Verified by: Automated continuous integration build checks verifying derivation compilation.
- Verified by: Exhaustive enum iteration unit tests verifying complete variant discovery.
- Verified by: Peer code review validating adherence to enum derivation standards.
- Violation handling: Pull requests introducing manual variant lists for iterable enums will be blocked during review.
- Violation handling: Static analysis or compilation warnings regarding unused or missing enum traits must be resolved prior to merge.
- Exception process: Submit an architectural review request outlining why strum IntoEnumIterator is unsuitable for the target enumeration.
- Exception process: Document approved exceptions in the enum definition alongside structural justification.
