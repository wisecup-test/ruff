---
version: 2
name: cbb3c830-3b6c-4766-b183-782fc10f2a57-adoption-of-ty-extensions-protocol-and-contract-definitions-systems-requiring-structural-interface-typing-sequence
description: "Adoption of ty_extensions Protocol and Contract Definitions: Systems Requiring Structural Interface Typing Sequence"
metadata:
  actual:
    adr_id: cbb3c830-3b6c-4766-b183-782fc10f2a57
    status: accepted
    candidate_group_id: 9cefa303-c2f6-4e0d-82d9-59f836a843ea
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# Adoption of ty_extensions Protocol and Contract Definitions: Systems Requiring Structural Interface Typing Sequence

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `ty_extensions/**`

## Context

- The codebase contains type definitions that specify structural protocols for data structures such as named tuples and asynchronous iterators.
- Static type analysis requires structural conformance definitions that accommodate invariance constraints without rejecting valid subtypes.
- The pattern is isolated to a single definition artifact without widespread multi-module adoption observed in the repository.

## Problem Statement

Standard class inheritance cannot express structural compatibility across heterogeneous named tuple and sequence types without causing type invariance failures during static analysis. Without centralized structural protocol definitions, distinct components risk implementing conflicting or overly restrictive interface signatures.

## Decision

- **R-CBB3C830-001** MUST: Systems requiring structural interface typing for sequence and mapping representations MUST import protocols and contract assertions from the ty_extensions module rather than defining custom ad-hoc interface protocols.

## Policy Block

In scope:

- Type interface declarations requiring structural compatibility with standard sequence and mapping abstractions.
- Static contract assertions and subtype implication checks.

Out of scope:

- Nominal inheritance hierarchies where concrete runtime base classes are strictly required.
- Dynamic runtime object manipulation where static typing contracts are not evaluated.

Exceptions:

- **EXC-20-001** Third-party libraries require concrete runtime base classes instead of structural protocols
  Approval: Architecture review board
  Documentation: Record rationale in the interface module documentation

## Rationale

- Centralizing structural protocols in ty_extensions ensures consistent static contract validation across the codebase.
- Utilizing generalized element types in ClassVar annotations avoids static assignability rejections caused by attribute invariance.
- Defining protocol methods with flexible arguments ensures assignability across varying concrete signatures without requiring runtime dispatch modifications.

## Consequences

Positive:

- Standardizes structural interface contracts across sequence and tuple data models.
- Prevents false-positive type checker errors by properly modeling protocol attribute invariance.
- Enables uniform static contract verification using declarative assertions.

Negative:

- Requires ongoing synchronization with underlying language specification updates across execution environments.
- Permissive method signatures in structural protocols may reduce strictness for argument count checking during static analysis.

## Alternatives

- Rely exclusively on standard nominal inheritance and concrete base classes (rejected)
  Rejected because: Nominal inheritance couples disparate data models to concrete base classes and fails to validate structural conformance on third-party instances.
  When valid: When all consuming classes are strictly controlled and nominal subtyping provides required runtime behavior.
- Define localized ad-hoc structural protocols inside individual consuming modules (rejected)
  Rejected because: Localized definitions lead to divergent invariance handling, signature discrepancies, and duplicated contract logic.
  When valid: When an interface is strictly private to an isolated module and never exposed across boundaries.

## Risks

- Protocol method signatures with generalized arguments may permit invalid call patterns at static analysis time.
  Mitigation: Supplement protocol checks with static contract assertions and comprehensive test coverage for call sites.
  Owner: engineering team
- Changes in underlying language specifications between minor releases may alter protocol assignment behavior.
  Mitigation: Track specification updates during lock file maintenance and review protocol stubs during dependency upgrades.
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
- Ensure protocol attribute definitions explicitly account for static type invariance constraints across container elements.
- Verify that contract assertions evaluate exclusively during static analysis stages without generating runtime side effects.

## Continuation Context

Verify commands:

- Discover and run the project type checking verification task to validate protocol conformance and contract assertions.
- Discover and run the automated test suite to ensure runtime behaviors conform to structural protocol expectations.

Accept when:

- Static type checking completes with zero errors across all protocol definitions and contract assertions.
- All automated test suites pass without regression in protocol-dependent modules.

## Enforcement

- Verified by: Automated static analysis checks executed in the continuous integration pipeline.
- Verified by: Peer code review verifying adherence to protocol definitions and contract assertions.
- Violation handling: Pull requests with failing static analysis or unapproved ad-hoc protocols are blocked from merging.
- Violation handling: Non-conforming type signatures must be refactored to use established protocol definitions.
- Exception process: Submit an architecture exception request detailing why the centralized protocol is incompatible, requiring sign-off from the technical lead.
