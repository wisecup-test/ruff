---
version: 2
name: fa4e5e53-5405-4f74-bdee-015607e611d8-adopt-static-assertions-for-compile-time-data-structure-size-verification-consumer-discover-project-dependency-manifest-resolve
description: "Adopt static_assertions for Compile-Time Data Structure Size Verification: Consumer Discover Project Dependency Manifest Resolve"
metadata:
  actual:
    adr_id: fa4e5e53-5405-4f74-bdee-015607e611d8
    status: accepted
    candidate_group_id: 00f38fc9-9f81-4120-bd1c-a454abc26fc5
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adopt static_assertions for Compile-Time Data Structure Size Verification: Consumer Discover Project Dependency Manifest Resolve

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- High-throughput parser and lexer components process large volumes of syntax trees and tokens where data structure sizing directly influences cache locality, heap allocation pressure, and parsing throughput.
- Unintentional size increases in foundational data representations such as lexical indentation descriptors and error structures can degrade overall system performance.
- Adopting static assertions enables mechanical compile-time verification of type memory layouts, catching regressions during compilation rather than during execution.

## Problem Statement

Data structures utilized across parsing and lexing pipelines must maintain deterministic memory footprints to prevent cache line bloat and unintentional allocation overhead. Without automated compile-time size verification, refactoring or adding fields to core types risks silent size regressions that degrade parser throughput across execution paths.

## Decision

- **R-FA4E5E53-001** MUST: The consumer MUST discover the project dependency manifest and resolve the exact locked version of static_assertions from the project resolution artifact before introducing or updating static assertion calls.

## Policy Block

In scope:

- Definitions of core data structures, syntax tree components, tokens, indentation models, and error descriptors within parser components.

Out of scope:

- High-level orchestration logic, transient diagnostic formatters, and purely runtime-allocated dynamically sized collections.

## Rationale

- Memory footprint guarantees in core parsing types prevent unexpected memory regressions and maintain efficient cache behavior across critical paths.
- Employing static_assertions::assert_eq_size transfers validation to compilation time, introducing zero runtime CPU overhead or binary execution penalty.
- Static assertion failures produce immediate compiler diagnostics during build cycles, providing clear failure points when layout invariants are violated.

## Consequences

Positive:

- Compile-time guarantees ensure that memory layout regressions in core data types are prevented prior to deployment.
- Zero runtime performance overhead for validating structural size constraints across parser data types.
- Explicit size declarations serve as active architectural documentation for expected memory footprints.

Negative:

- Modifying struct or enum fields that alter layout size requires explicit updates to assertion statements, increasing refactoring overhead.
- Target architecture alignment differences may necessitate conditional size declarations across varied platform targets.

## Alternatives

- Runtime size assertions in unit tests (rejected)
  Rejected because: Runtime test assertions defer layout regression detection to test execution time rather than failing immediately at compilation, and they do not guard non-test compilation targets.
  When valid: When types contain dynamically sized structures or runtime-configured buffers that cannot be evaluated at compile time.
- Manual review of struct layouts without automated assertions (rejected)
  Rejected because: Manual inspection is error-prone and frequently fails to identify subtle field alignment, padding, or enum discriminant size changes.
  When valid: When prototyping exploratory data structures before memory layout boundaries stabilize.

## Risks

- Platform-specific pointer widths or alignment rules could cause static size assertions to fail across diverse compilation targets.
  Mitigation: Target size assertions against target-independent representations or scope assertions to specific architecture configurations where appropriate.
  Owner: engineering team
- Assertion updates may be accepted without evaluating whether an enlarged data structure harms parser performance.
  Mitigation: Require review and performance profiling for any change that increments asserted type sizes.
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
- Place static_assertions::assert_eq_size statements immediately following type definitions or within dedicated module verification scopes to keep size contracts close to structural declarations.
- When computing expected sizes for composite structures, account for field order, enum discriminants, and compiler padding rules.

## Continuation Context

Verify commands:

- Discover the project build manifest and run the primary compilation command to confirm all static size assertions succeed.
- Discover the project test runner and execute test targets to verify size assertion suites.

Accept when:

- Compilation succeeds without static assertion failures across all guarded type declarations.
- Test suites execute successfully with all assertion verification scopes evaluating to valid states.

## Enforcement

- Verified by: Continuous integration compile and check workflows.
- Verified by: Peer code review verification for any changes affecting asserted data structure sizes.
- Violation handling: Compilation failure prevents build completion and blocks pull request merges.
- Violation handling: Changes that modify asserted types without updating or justifying static assertions must be revised before approval.
- Exception process: Submit an architectural review request explaining why a specific type cannot maintain compile-time size invariants, accompanied by benchmark data.
