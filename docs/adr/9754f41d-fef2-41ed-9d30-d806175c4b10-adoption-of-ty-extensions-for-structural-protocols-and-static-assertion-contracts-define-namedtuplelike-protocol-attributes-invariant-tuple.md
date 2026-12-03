---
version: 2
name: 9754f41d-fef2-41ed-9d30-d806175c4b10-adoption-of-ty-extensions-for-structural-protocols-and-static-assertion-contracts-define-namedtuplelike-protocol-attributes-invariant-tuple
description: "Adoption of ty_extensions for Structural Protocols and Static Assertion Contracts: Define Namedtuplelike Protocol Attributes Invariant Tuple"
metadata:
  actual:
    adr_id: 9754f41d-fef2-41ed-9d30-d806175c4b10
    status: accepted
    candidate_group_id: 4904c7ee-2a7e-4432-bbb1-6eeff193a1c2
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# Adoption of ty_extensions for Structural Protocols and Static Assertion Contracts: Define Namedtuplelike Protocol Attributes Invariant Tuple

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `ty_extensions/**`

## Context

- Static typing frameworks require structural subtyping protocols to represent complex compound types without enforcing nominal inheritance from concrete runtime classes.
- Standard typing structures for named tuples encounter attribute invariance limitations when substituted across differing tuple shapes.
- Static verification suites require declarative contract primitives to evaluate type assignability and subtype implications deterministically at type-checking time.
- The module ty_extensions centralizes specialized typing protocols and contract assertions by adapting standard typing modules for strict structural validation.

## Problem Statement

Standard runtime collections and default typing modules enforce rigid attribute invariance and nominal inheritance that prevent flexible subtyping of named tuples and fail to provide declarative contracts for static type verification. Without specialized structural protocols and subtyping primitives, static analysis components cannot reliably model or verify assignability across heterogeneous tuple structures and sequence implementations.

## Decision

- **R-9754F41D-001** MUST: MUST define NamedTupleLike protocol attributes with invariant tuple broadness for member fields and variable positional and keyword argument wildcards on mutation methods to preserve assignability across distinct named tuple definitions.

## Policy Block

In scope:

- Structural protocol definitions for tuple-like and sequence interfaces.
- Static contract assertions and subtyping implication checks.
- Type interface stubs and typing extension modules.

Out of scope:

- Runtime data processing logic that does not participate in static type checking or protocol verification.
- Standard collection types with direct nominal inheritance where protocol abstraction is unnecessary.

## Rationale

- The module ty_extensions provides protocol definitions such as NamedTupleLike that accommodate attribute invariance through broad tuple field typing and variadic callable signatures.
- Contract primitives including static_assert and implies_subtype_of establish explicit, verifiable boundaries for static type checking without requiring runtime test execution.
- Relying on standard typing imports while isolating custom protocols in ty_extensions decouples internal type rules from third-party runtime package requirements.

## Consequences

Positive:

- Ensures uniform structural compatibility across named tuple representations without nominal inheritance friction.
- Enables declarative static verification of type relationships and subtyping rules prior to execution.
- Provides clean abstraction boundaries for asynchronous and synchronous iterable interfaces.

Negative:

- Increases maintenance responsibility for keeping vendored protocol definitions aligned with platform runtime updates.
- Requires team familiarity with structural subtyping nuances such as attribute invariance and wildcard callable semantics.

## Alternatives

- Rely exclusively on standard library typing and collections modules without extension protocols (rejected)
  Rejected because: Standard library named tuple types lack permissive protocol members, causing false-positive type check failures due to invariance.
  When valid: Valid only in small projects where nominal subclassing is strictly enforced and dynamic named tuple duck typing is absent.
- Implement nominal abstract base classes instead of structural Protocol classes (rejected)
  Rejected because: Abstract base classes impose runtime inheritance requirements and cannot validate third-party types that do not explicitly inherit from the base class.
  When valid: Valid in internal class hierarchies where explicit inheritance is preferred over duck typing.

## Risks

- Divergence between vendored protocol signatures and upstream platform runtime behaviors over subsequent releases.
  Mitigation: Periodically audit typing stubs against authoritative platform documentation and update conditional guards accordingly.
  Owner: engineering team
- Overuse of permissive broad typing in protocol members degrading type safety in downstream modules.
  Mitigation: Constrain broad member typing strictly to protocol interfaces where structural assignability demands variance compensation.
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
- Implement NamedTupleLike with broad tuple field types to ensure subtype variance rules do not reject valid named tuple instances.
- Utilize conditional platform checks when exposing protocol methods that are only supported in specific runtime environments.

## Continuation Context

Verify commands:

- Discover the repository test runner from the project configuration and execute static type validation against all protocol definitions.
- Discover the linting script declared in the project repository and run static contract verification to assert subtype implications.

Accept when:

- Static type analysis passes without attribute variance or assignability errors when checking protocol implementations.
- All static contract assertion statements evaluate to valid subtyping proofs during type evaluation.

## Enforcement

- Verified by: Continuous integration static type checking and contract validation checks.
- Verified by: Peer code review verification of typing protocol definitions and contract assertions.
- Violation handling: Pull requests introducing failing static assertions or non-compliant protocol definitions are blocked from merging until resolved.
- Exception process: Submit an architectural review request with justification when standard library protocols must supersede custom extension protocols.
