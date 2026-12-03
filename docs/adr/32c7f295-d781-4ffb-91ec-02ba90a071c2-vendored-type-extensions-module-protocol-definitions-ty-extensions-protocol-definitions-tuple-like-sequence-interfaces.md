---
version: 2
name: 32c7f295-d781-4ffb-91ec-02ba90a071c2-vendored-type-extensions-module-protocol-definitions-ty-extensions-protocol-definitions-tuple-like-sequence-interfaces
description: "Vendored Type Extensions Module Protocol Definitions (ty_extensions): Protocol Definitions Tuple Like Sequence Interfaces"
metadata:
  actual:
    adr_id: 32c7f295-d781-4ffb-91ec-02ba90a071c2
    status: accepted
    candidate_group_id: a2cc01aa-f9fa-4d43-8320-9db3feaf244a
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# Vendored Type Extensions Module Protocol Definitions (ty_extensions): Protocol Definitions Tuple Like Sequence Interfaces

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `ty_extensions/**`

## Context

- The codebase defines custom type stubs and protocols within an internal typing extension module
- Standard structural typing protocols require specialized signatures to maintain assignability for concrete named tuple implementations
- Static analysis evidence is restricted to a single stub definition file, reflecting limited cross-module adoption

## Problem Statement

Standard library typing definitions for named tuples and iterators enforce strict invariance and call signatures that prevent static type checkers from treating valid concrete implementations as assignable to general structural protocols.

## Decision

- **R-32C7F295-001** SHOULD: Protocol definitions for tuple-like and sequence interfaces SHOULD declare field types with generalized tuple types and variadic callable signatures to maintain assignment compatibility with specialized concrete implementations.

## Policy Block

In scope:

- Structural subtyping protocols and static assertion contracts defined within the internal typing extensions module

Out of scope:

- Concrete runtime data structures and general application business logic outside typing stubs

## Rationale

- Evidence indicates single-file stub definitions providing specialized protocol compatibility for named tuples and iterators
- Generalizing field types and parameter signatures in protocol stubs ensures assignability across concrete standard library types
- Single-file scope and reliance on built-in typing modules indicates narrow architectural footprint, warranting low confidence assessment

## Consequences

Positive:

- Provides structural typing interfaces for named tuples and asynchronous iterators that satisfy static analysis contracts
- Ensures static type checkers accept concrete classes with precise field types without invariance conflicts

Negative:

- Permissive callable parameter signatures trade strict runtime argument validation for static assignability compatibility
- Isolated single-file stub definitions risk maintenance overhead and divergence as language typing specifications evolve

## Alternatives

- Rely exclusively on standard library protocol definitions without specialized internal stub declarations (rejected)
  Rejected because: Standard library definitions lack structural assignability adaptations for named tuples and internal static contract assertions
  When valid: When specialized structural subtyping adaptations are not required by downstream static analysis tooling
- Adopt an external third-party typing extension library distribution (rejected)
  Rejected because: External distributions introduce potential version divergence and lack custom static contract assertions needed for internal tooling
  When valid: When an external dependency is permissible and internal static assertions are not required

## Risks

- Loose parameter signatures on protocol methods allow unintended call patterns if used outside static type evaluation
  Mitigation: Enforce static type checking in continuous integration and document protocol interfaces as purely structural definitions
  Owner: Engineering team
- Single-file scope limits visibility and risks divergence if alternative typing stubs are added elsewhere
  Mitigation: Audit type stub definitions periodically and centralize all structural protocol definitions within the designated module
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Discover the active language runtime and type checker configurations from the repository environment before authoring new protocol definitions
- Maintain structural protocol member variance declarations aligned with typing specification requirements for structural subtyping

## Continuation Context

Verify commands:

- Discover the repository test runner from the project manifests and execute the test suite covering type extensions.
- Discover the static analysis and type checking verification scripts from the project configuration and execute them across the type definitions.

Accept when:

- All type stub protocol definitions pass static type verification without assignability errors.
- Static assertion contracts and protocol subtyping checks execute cleanly against the target environment.

## Enforcement

- Verified by: Automated continuous integration pipelines executing static analysis and type checker checks
- Verified by: Architecture and code review on pull requests modifying internal typing stub definitions
- Violation handling: Pull requests introducing non-compliant protocol signatures or unverified type contracts are blocked from merging until resolved
- Exception process: Propose documented exceptions to the engineering team with static analysis test cases demonstrating technical necessity
