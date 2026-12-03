---
version: 2
name: e7feccdd-485d-4706-89d6-db6a68061a31-anyhow-library-adoption-for-flexible-error-handling-and-test-propagation-internal-test-functions-harnesses-non-contractual
description: "anyhow Library Adoption for Flexible Error Handling and Test Propagation: Internal Test Functions Harnesses Non Contractual"
metadata:
  actual:
    adr_id: e7feccdd-485d-4706-89d6-db6a68061a31
    status: accepted
    candidate_group_id: c7a811f5-35d2-4795-9981-4d57cbb1a8e7
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# anyhow Library Adoption for Flexible Error Handling and Test Propagation: Internal Test Functions Harnesses Non Contractual

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- The codebase maintains extensive test harnesses, rule validation suites, and internal helper utilities that encounter diverse fallible operations.
- Defining bespoke typed error enums for test-only code paths and internal helpers introduces significant maintenance overhead without functional benefit.
- Static analysis reveals widespread adoption of anyhow::Result across thirty-five files to streamline error bubbling and diagnostic execution.

## Problem Statement

Internal test suites and utility functions interact with diverse fallible operations, such as path traversal, fixture loading, and diagnostic assertions. Requiring custom, strongly-typed error enums for these non-contractual paths creates significant boilerplate and maintenance drag, while raw unwrap calls prevent clean test failure propagation and diagnostic reporting.

## Decision

- **R-E7FECCDD-001** MUST: Internal test functions, test harnesses, and non-contractual helper utilities MUST use anyhow::Result as their standardized return type for fallible operations.

## Policy Block

In scope:

- Internal test modules, test runners, and rule verification suites across the workspace.
- Internal helper modules and diagnostic utilities where callers do not require programmatic error discrimination.

Out of scope:

- Public API contracts, exported crate interfaces, and diagnostic reporter boundaries.
- Performance-critical inner parsing loops requiring zero-allocation error handling.

Exceptions:

- **EXC-20-001** A test fixture or harness specifically validates discrete error variants using custom typed matching.
  Approval: Core maintainers review
  Documentation: Inline commentary explaining the necessity of concrete error types over dynamic propagation.

## Rationale

- Static analysis shows consistent adoption of anyhow::Result across thirty-five test and utility files, establishing an established codebase convention.
- Adopting dynamic error propagation in test suites and internal utilities avoids boilerplate enum maintenance while preserving clean error bubbling.
- Confining dynamic errors to internal boundaries preserves strongly-typed domain guarantees for external library consumers.

## Consequences

Positive:

- Eliminates repetitive error definition boilerplate across dozens of rule test suites and internal utilities.
- Enables seamless propagation of diverse I/O, parsing, and diagnostic errors via standard operator bubbling.
- Standardizes fallible function signatures across unit test harnesses and helper routines.

Negative:

- Dynamic error boxing introduces minor allocation overhead unsuitable for tight inner analysis loops.
- Loss of static compile-time error variant checking for internal failure propagation.
- Risk of accidental exposure of dynamic errors across external crate boundaries if not strictly governed.

## Alternatives

- Exhaustive bespoke error enumerations for test harnesses and utility helpers (rejected)
  Rejected because: Imposes substantial boilerplate maintenance and redundant enum definitions for failure modes that only require bubbling rather than programmatic branching.
  When valid: At public crate interfaces where downstream consumers require exhaustive matching on discrete failure variants.
- Standard library boxed error trait objects without specialized library ergonomics (rejected)
  Rejected because: Lacks ergonomic context propagation, backtrace capture, and convenient conversion traits provided by standard error handling crates.
  When valid: Minimal standalone environments where external dependencies are strictly prohibited.

## Risks

- Dynamic error leakage across public crate boundaries degrading consumer type safety.
  Mitigation: Enforce boundary review checks to guarantee public interfaces declare explicit typed error enums rather than dynamic error trait objects.
  Owner: Core architecture team
- Allocation overhead from error boxing in performance-critical analysis paths.
  Mitigation: Restrict dynamic error propagation to test infrastructure, CLI handlers, and non-hotpath helper utilities.
  Owner: Performance and infrastructure team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Import anyhow::Result at module scope in test files and internal helpers to establish standardized return types.
- Leverage question-mark operator propagation to bubble fallible fixture setups and path resolutions cleanly.

## Continuation Context

Verify commands:

- Discover the repository build and test orchestration system, then execute the automated test runner targeting test suites and helper modules.
- Discover the static analysis toolchain configured in the repository and verify that anyhow::Result remains confined to internal modules and test harnesses.

Accept when:

- All test cases returning anyhow::Result compile successfully and pass verification suites.
- No public API surface or exported crate interface exposes dynamic anyhow error types.
- The resolved dependency version of the error handling library matches the authoritative lock artifact.

## Enforcement

- Verified by: Continuous integration automated test runs validating all test harnesses and helper modules.
- Verified by: Code review verifying that dynamic error types remain confined to internal modules and test suites.
- Violation handling: Flag and block merge requests that expose anyhow::Result across public crate boundaries.
- Violation handling: Require refactoring of non-compliant public signatures to use explicit domain error types.
- Exception process: Submit an architectural exception request documenting why typed error variants cannot be employed at a boundary interface.
- Exception process: Obtain approval from project maintainers prior to merging deviations from error propagation boundaries.
