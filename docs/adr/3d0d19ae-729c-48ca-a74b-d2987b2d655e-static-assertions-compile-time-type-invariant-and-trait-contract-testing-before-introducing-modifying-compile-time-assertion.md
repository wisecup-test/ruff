---
version: 2
name: 3d0d19ae-729c-48ca-a74b-d2987b2d655e-static-assertions-compile-time-type-invariant-and-trait-contract-testing-before-introducing-modifying-compile-time-assertion
description: "static_assertions Compile-Time Type Invariant and Trait Contract Testing: Before Introducing Modifying Compile Time Assertion"
metadata:
  actual:
    adr_id: 3d0d19ae-729c-48ca-a74b-d2987b2d655e
    status: accepted
    candidate_group_id: 862339e4-5ff1-4b08-85ce-90dcb3b9bda5
    evidence:
      source: deep
  scope:
    root: crates/ruff_index
    paths:
      - src/**
---

# static_assertions Compile-Time Type Invariant and Trait Contract Testing: Before Introducing Modifying Compile Time Assertion

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_index`

Applies to:
- `src/**`

## Context

- Core compiler indexing structures require strict memory optimization and predictable layout guarantees to avoid excessive allocations and cache misses across compiler phases.
- Relying purely on runtime unit tests to detect layout regressions or trait contract regressions introduces latency and risks silent memory inflation if optional type niche optimizations fail.
- The codebase integrates static_assertions to evaluate type size parity and trait conformance directly during compilation within unit test modules.

## Problem Statement

Index primitives and newtype identifiers must maintain zero-overhead memory layouts, specifically ensuring that wrapping an index in an optional container incurs no size penalty due to compiler niche optimization. Traditional runtime unit tests only execute assertions when explicitly run and cannot prevent layout regressions during early compilation stages. Without compile-time type assertions, accidental trait omissions or field additions that break memory compactness can bypass developer verification, leading to performance degradation across data structures that store millions of index entries.

## Decision

- **R-3D0D19AE-001** MUST: Before introducing or modifying compile-time assertion dependencies, consumers MUST inspect the repository dependency manifest and authoritative lock artifact to verify the exact resolved version and ensure all invoked macros exist in that specific version documentation.

## Policy Block

In scope:

- Unit test modules verifying newtype index definitions, compact primitives, and core data structure layout invariants.
- Types requiring static validation of trait contracts and compiler niche optimization parity.

Out of scope:

- High-level integration tests, end-to-end compiler test suites, and dynamic runtime behavioral validation.
- External API boundary schemas and non-critical data structures where type size optimization is not an architectural constraint.

## Rationale

- Employing static_assertions macro invocations within test modules shifts layout regression detection from runtime execution to compilation, failing builds immediately if a struct size changes.
- Using assert_eq_size guarantees that optional representations leverage compiler niche optimization, ensuring collections of optional indices consume minimal memory.
- Invoking assert_impl_all establishes compile-time regression guards ensuring that core index types continuously satisfy essential ordering and comparison contracts required by downstream collections.

## Consequences

Positive:

- Compile-time detection of memory layout regressions prevents silent struct size expansion before test execution.
- Guaranteed niche optimization verification ensures optional index types remain zero-overhead across data structures.
- Deterministic trait compliance enforcement catches missing contract implementations during the build phase.

Negative:

- Static assertion macro expansions contribute marginally to compilation time across test builds.
- Diagnostic error messages from failed compile-time assertions can be less detailed than runtime assertion diffs.

## Alternatives

- Pure runtime assertion validation of type sizes and trait behavior inside test functions (rejected)
  Rejected because: Runtime verification only executes after successful compilation and requires test harness execution to discover layout regressions, increasing feedback latency.
  When valid: Valid when assertions depend on runtime environment variables or dynamic allocations that cannot be evaluated at compile time.
- Manual code review and documentation conventions for struct sizes and trait derivations (rejected)
  Rejected because: Human inspection is prone to error and cannot guarantee that subtle compiler representation changes or field adjustments preserve niche optimizations.
  When valid: Valid only in environments where macro-based compile-time reflection is unavailable.

## Risks

- Compiler representation changes across compiler versions could trigger unexpected static assertion failures on niche optimizations.
  Mitigation: Pin compiler toolchains through repository configuration artifacts and validate layout invariants across supported compiler releases.
  Owner: engineering team
- Cryptic compiler diagnostics from failed static assertion macros can increase debugging time for developers unfamiliar with the macros.
  Mitigation: Document expected type invariants and compile-time macro behavior within test module comments.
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
- Place static_assertions macro invocations directly inside test modules to isolate build-time assertion overhead from production compilation units.
- Combine compile-time assert_eq_size and assert_impl_all checks with runtime unit tests that exercise boundary values and expected panic invariants.

## Continuation Context

Verify commands:

- Discover the repository build script or test runner configuration and execute the unit test suite targeting the index crate.
- Execute the repository compile-time verification workflow to confirm that all static assertion macros expand and compile without errors.

Accept when:

- The compilation workflow completes without static assertion macro evaluation failures on type size or trait contracts.
- All runtime unit test functions verifying boundary limits and panic expectations pass successfully.

## Enforcement

- Verified by: Automated continuous integration build pipelines that compile test configurations.
- Verified by: Peer code review auditing new index type definitions for mandatory static layout assertions.
- Violation handling: Compilation failure occurs automatically if a static assertion fails, blocking continuous integration pipelines.
- Violation handling: Pull requests omitting compile-time type assertions for new index primitives are flagged during code review.
- Exception process: Exceptions for non-optimized or dynamic types must be documented in code comments detailing why static layout guarantees are inapplicable.
