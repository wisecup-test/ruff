---
version: 2
name: cab39a5b-5b0c-4f8a-b29e-f83050bba498-ty-extensions-structural-protocol-architecture-protocol-attributes-representing-tuple-fields-annotate
description: "ty_extensions Structural Protocol Architecture: Protocol Attributes Representing Tuple Fields Annotate"
metadata:
  actual:
    adr_id: cab39a5b-5b0c-4f8a-b29e-f83050bba498
    status: accepted
    candidate_group_id: 2f3761a7-08c0-4dab-a826-3c42e0041d38
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# ty_extensions Structural Protocol Architecture: Protocol Attributes Representing Tuple Fields Annotate

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `ty_extensions/**`

## Context

- External public interfaces require structural subtyping contracts that allow disparate tuple and collection implementations to satisfy a common protocol.
- Static type checkers enforce invariance on protocol attributes, which causes assignability failures when concrete implementations supply more specific field tuple types.
- Callable protocol signatures reject implementations when parameter arity or positional constraints diverge between runtime versions.

## Problem Statement

Concrete named tuple and iterable implementations across runtime environments exhibit divergent attribute and method signatures, preventing static type checkers from recognizing structural equivalence without explicit protocol relaxations.

## Decision

- **R-CAB39A5B-001** MUST: Protocol attributes representing tuple fields MUST annotate the container with invariant Any element types rather than specific string element types to preserve structural assignability from concrete subtypes.

## Policy Block

In scope:

- Definitions of public protocol stubs and structural contracts in ty_extensions
- Type interface definitions modeling named tuple and iterator interfaces

Out of scope:

- Nominal class hierarchies that do not rely on Protocol structural subtyping
- Private internal implementation helpers that are not exposed as public type stubs

## Rationale

- Defining structural contracts via Protocol allows consumers to write functions accepting heterogeneous named tuple structures without depending on concrete class inheritance.
- Declaring ClassVar field tuples with Any elements resolves attribute invariance rejections while preserving structural access guarantees.
- Using untyped variable arguments on replacement methods satisfies the callable subtyping specification where dual variadic parameters match arbitrary concrete method signatures.

## Consequences

Positive:

- Enables static typing interoperability between standard collections and typing named tuples without runtime overhead.
- Maintains structural assignability across varying runtime environment versions without breaking invariant type checks.
- Decouples public API consumers from concrete class hierarchies through structural interfaces.

Negative:

- Loosens static type specificity for protocol attributes and method arguments, deferring some element-level type errors.
- Requires ongoing maintenance of version-conditional method guards as the underlying runtime standard library evolves.

## Alternatives

- Relying on nominal subtyping with inheritance from standard library base classes (rejected)
  Rejected because: Nominal subtyping fails to accept structurally identical classes created dynamically or via distinct factory mechanisms.
  When valid: When all implementations can inherit directly from a shared base class in a controlled internal hierarchy.
- Annotating protocol field attributes with concrete string tuple types (rejected)
  Rejected because: Protocol attribute invariance causes static type checkers to reject concrete instances with fixed-length field tuples.
  When valid: When concrete implementations do not define specialized field tuple types.

## Risks

- Permissive parameter signatures on protocol methods might obscure runtime argument mismatches during static analysis.
  Mitigation: Accompany protocol stubs with static assertion contract tests verifying assignability against known concrete implementations.
  Owner: engineering team
- New runtime releases may introduce additional methods or signature shifts that cause protocol divergence.
  Mitigation: Automate protocol conformance verification against supported runtime releases in continuous integration.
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
- When adding protocols that describe container types, verify attribute variance rules to prevent invariant assignability failures on concrete subtypes.
- Consult runtime release notes and typing specifications when introducing conditional protocol methods across runtime boundaries.

## Continuation Context

Verify commands:

- Discover and execute the repository type-checking test suite to verify structural protocol assignability.
- Discover and run the project static contract verification suite to ensure static assertions pass.

Accept when:

- All structural protocol stubs pass static type validation without assignability errors across concrete target classes.
- All static assertions and subtyping checks in the test suite execute without failure.

## Enforcement

- Verified by: Continuous integration pipelines running automated static type analysis on type stub definitions.
- Verified by: Peer review on pull requests modifying public typing interfaces and protocol stubs.
- Violation handling: Pull requests introducing non-assignable protocol signatures or unverified runtime methods are blocked from merging.
- Violation handling: Static type checking failures in CI require correction of attribute variance or callable parameterizations before approval.
- Exception process: Exceptions must be submitted via architectural review issue detailing why structural assignability cannot be achieved under standard protocol rules.
- Exception process: Temporary waivers require sign-off by the type system maintainers and documented tracking issues.
