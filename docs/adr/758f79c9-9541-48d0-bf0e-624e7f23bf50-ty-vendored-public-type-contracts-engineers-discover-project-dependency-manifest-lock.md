---
version: 2
name: 758f79c9-9541-48d0-bf0e-624e7f23bf50-ty-vendored-public-type-contracts-engineers-discover-project-dependency-manifest-lock
description: "ty_vendored Public Type Contracts: Engineers Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 758f79c9-9541-48d0-bf0e-624e7f23bf50
    status: accepted
    candidate_group_id: 6599fd4a-920b-489e-a7c0-2babfcf41c49
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - src/**
      - ty_extensions/**
---

# ty_vendored Public Type Contracts: Engineers Discover Project Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `src/**`
- `ty_extensions/**`

## Context

- Static analysis and type checking systems require authoritative type definitions and structural protocol interfaces that may not exist or may be underspecified in runtime standard libraries.
- Direct dependency on external host filesystems for standard library stubs introduces runtime latency, filesystem drift, and environment inconsistency across deployment targets.
- Protocol subtyping rules for invariant container attributes and method callable signatures require specialized type annotations to avoid spurious type compatibility failures.
- Packaging type stubs into an in-memory virtual filesystem layer enables fast, deterministic stub resolution without disk access during type evaluation.

## Problem Statement

Static analysis components require access to consistent, immutable Python type stubs and custom structural protocol definitions without incurring host filesystem I/O overhead or depending on external system installations. Standard type stub definitions often lack specialized structural protocols or impose invariant typing constraints that break assignability for valid runtime objects, while distributed environments risk filesystem drift if stubs are read from mutable disk directories.

## Decision

- **R-758F79C9-001** MUST: Engineers MUST discover the project dependency manifest and lock artifact to resolve and verify the exact locked version of any external typing or runtime dependency prior to introducing or modifying contract interfaces.

## Policy Block

In scope:

- All public type stub definitions, structural protocol interfaces, and static type assertions maintained within the project.
- All internal compiler and type checker operations querying vendored stubs through the virtual filesystem layer.

Out of scope:

- User-authored project source code outside the vendored stubs repository.
- Dynamic runtime inspection mechanisms that do not rely on static type interface stubs.

## Rationale

- Centralizing type stubs in ty_vendored and distributing them through VendoredFileSystem ensures zero-I/O in-memory lookups and completely deterministic resolution across environments.
- Using Protocol classes with invariant-safe tuple definitions and variadic signatures in ty_extensions allows structural subtyping to accurately reflect runtime behavior for standard structures.
- Dedicated static contract primitives like static_assert and implies_subtype_of provide formal static guarantees directly in type stub signatures without runtime overhead.

## Consequences

Positive:

- Deterministic, hermetic type resolution across all execution environments without external filesystem dependencies.
- Accurate structural protocol compatibility that accommodates invariance and callable subtyping rules.
- High-performance in-memory stub resolution backed by embedded archives.

Negative:

- Increased binary size due to embedding compiled archive bytes into the distributable.
- Maintenance overhead to synchronize vendored stubs and protocol definitions with upstream type ecosystem changes.

## Alternatives

- Reading stubs directly from the host filesystem at runtime (rejected)
  Rejected because: Host filesystem reads introduce runtime I/O latency, require external stub directory distribution, and risk environment-dependent inconsistencies or missing files.
  When valid: When rapid local stub editing is required during active standalone stub authoring.
- Relying exclusively on standard library type definitions without structural protocol extensions (rejected)
  Rejected because: Standard library stubs lack explicit invariant accommodation for named tuple attributes and custom static contract assertions.
  When valid: When building minimal type systems that only support basic nominal types.

## Risks

- Vendored type stubs become stale relative to upstream standard library updates.
  Mitigation: Establish automated synchronization tests to verify stub consistency and structural integrity between the vendored directory and embedded virtual filesystem.
  Owner: Compiler and Typing Infrastructure Team
- Overly permissive protocol signatures could mask subtle typing bugs in consumer code.
  Mitigation: Constrain variance relaxations strictly to documented protocol subtyping requirements and enforce rigorous unit test coverage.
  Owner: Type System Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure embedded virtual filesystem archives are regenerated during the build process to reflect any changes in the underlying vendored definitions.
- When declaring protocol attributes with invariant types, use top-level Any tuple elements so derived instances with specific types remain assignable.
- Verify that all public contract functions and protocols maintain structural equivalence across both synchronous and asynchronous iterator interfaces.

## Continuation Context

Verify commands:

- Discover and execute the project test runner to validate that embedded virtual filesystem tests pass and that archive consistency checks succeed.
- Discover and execute the repository type-checking suite to verify that structural protocol definitions and contract assertions compile without type errors.

Accept when:

- All vendored filesystem consistency tests pass, confirming that embedded virtual archive entries accurately match vendored directory contents.
- Type verification passes with zero errors across all structural protocol and static contract assertions.

## Enforcement

- Verified by: Continuous integration test suites validating virtual filesystem archive integrity and type contracts.
- Verified by: Automated static analysis checks enforcing protocol conformance.
- Verified by: Peer review by compiler infrastructure maintainers on any stub or protocol modifications.
- Violation handling: Pull requests failing virtual filesystem consistency or type assertion verification are blocked from merging.
- Violation handling: Unapproved host filesystem access paths within vendored operations trigger immediate test failures.
- Exception process: Exceptions for local development stub overrides require review and written sign-off from the compiler infrastructure team leads.
