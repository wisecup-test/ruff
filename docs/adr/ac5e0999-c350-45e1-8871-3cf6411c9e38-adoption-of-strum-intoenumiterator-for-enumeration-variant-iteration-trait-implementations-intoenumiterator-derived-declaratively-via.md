---
version: 2
name: ac5e0999-c350-45e1-8871-3cf6411c9e38-adoption-of-strum-intoenumiterator-for-enumeration-variant-iteration-trait-implementations-intoenumiterator-derived-declaratively-via
description: "Adoption of strum IntoEnumIterator for Enumeration Variant Iteration: Trait Implementations Intoenumiterator Derived Declaratively Via"
metadata:
  actual:
    adr_id: ac5e0999-c350-45e1-8871-3cf6411c9e38
    status: accepted
    candidate_group_id: 67273a92-78c1-4e99-bf57-34afc21d0c74
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of strum IntoEnumIterator for Enumeration Variant Iteration: Trait Implementations Intoenumiterator Derived Declaratively Via

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_workspace`

Applies to:
- `src/**`

## Context

- Configuration parsing, option normalization, and rule selection require exhaustive traversal across domain enumeration variants.
- Hand-written traversal routines and static variant lists introduce maintenance overhead and risk of drift when enumeration definitions evolve.
- Standardizing on declarative trait derivation centralizes variant definitions as the single source of truth across the workspace architecture.

## Problem Statement

Manual enumeration traversal and synchronization across configuration options and rule selectors introduce drift and maintenance overhead when domain variants change. A declarative, compile-time mechanism is required to guarantee exhaustive iteration across all variants without manual list maintenance.

## Decision

- **R-AC5E0999-001** SHOULD: Trait implementations for IntoEnumIterator SHOULD be derived declaratively via compile-time attribute macros rather than implemented through manual state-machine logic.

## Policy Block

In scope:

- Domain and configuration enumeration types requiring traversal across their variant sets.
- Workspace configuration options, rule selectors, and settings normalization modules.

Out of scope:

- Enumeration types containing complex variant payloads that cannot be instantiated statically without runtime input.
- External foreign types where procedural trait derivation cannot be applied.

Exceptions:

- **EXC-20-001** An enumeration contains non-unit variants with heterogeneous data payloads that cannot be statically constructed.
  Approval: Module maintainer approval during code review
  Documentation: Document the manual traversal pattern in the enumeration declaration docstring

## Rationale

- Trait derivation via strum IntoEnumIterator guarantees that adding a new enumeration variant automatically updates all consumers traversing the variant set.
- Adoption observed across configuration and options modules establishes a consistent architectural convention for variant iteration.
- Using compile-time macro generation eliminates boilerplate traversal functions and reduces bug surface area.

## Consequences

Positive:

- Eliminates synchronization errors between enumeration definitions and variant iteration logic.
- Provides compile-time verification that all enumeration variants are accounted for during traversal.
- Simplifies configuration validation, rule selection, and schema generation by standardizing traversal interfaces.

Negative:

- Adds a procedural macro dependency that increases compilation overhead.
- Requires developers to understand trait derivation semantics and associated attributes for custom variant behavior.

## Alternatives

- Manual maintenance of static variant arrays or slices on enumeration types (rejected)
  Rejected because: Hand-maintained collections silently drift out of synchronization when new enumeration variants are introduced without compiler enforcement.
  When valid: When working in constrained environments that prohibit procedural macro dependencies or trait derivation.
- Dynamic string reflection or string-to-enum parsing loops at runtime (rejected)
  Rejected because: Introduces runtime allocation and performance overhead while forfeiting compile-time variant guarantees.
  When valid: When enumeration variant lists must be dynamically defined or reconfigured at runtime outside the type system.

## Risks

- Changes to enumeration definitions could unexpectedly alter traversal ordering in consumers that rely on sequence.
  Mitigation: Rely on automated compile-time derivation and unit testing to ensure variant ordering and presence match expectations.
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
- Apply the IntoEnumIterator derive macro to enumeration definitions requiring exhaustive variant traversal across settings and options.
- Invoke the trait iterator method directly when normalizing options, validating configuration selectors, or constructing variant sets.

## Continuation Context

Verify commands:

- Discover the workspace test execution script and run all unit and integration tests covering configuration and option modeling modules.
- Discover the repository compilation command and verify that all modules deriving IntoEnumIterator compile cleanly without warnings or errors.

Accept when:

- All unit and integration test suites validating configuration parsing and option traversal pass without regressions.
- Static analysis and compilation succeed with all domain enumeration iterations derived via IntoEnumIterator.

## Enforcement

- Verified by: Automated test suite execution across configuration and option modeling modules.
- Verified by: Peer review checks ensuring no manual enumeration variant arrays are created.
- Violation handling: Pull requests introducing manual variant lists or omitting IntoEnumIterator on iterable enums must be blocked until remediated.
- Exception process: Submit an architectural exception request during code review detailing why declarative enum iteration cannot be used.
- Exception process: Obtain approval from module owners and provide explicit documentation on how variant synchronization is guaranteed.
