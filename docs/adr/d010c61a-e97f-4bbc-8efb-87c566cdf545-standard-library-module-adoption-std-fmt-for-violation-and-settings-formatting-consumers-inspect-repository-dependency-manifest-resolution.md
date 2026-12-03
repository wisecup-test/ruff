---
version: 2
name: d010c61a-e97f-4bbc-8efb-87c566cdf545-standard-library-module-adoption-std-fmt-for-violation-and-settings-formatting-consumers-inspect-repository-dependency-manifest-resolution
description: "Standard Library Module Adoption: std::fmt for Violation and Settings Formatting: Consumers Inspect Repository Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: d010c61a-e97f-4bbc-8efb-87c566cdf545
    status: accepted
    candidate_group_id: 292bf451-8100-4be1-b5f7-dc5f2b086074
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Standard Library Module Adoption: std::fmt for Violation and Settings Formatting: Consumers Inspect Repository Dependency Manifest Resolution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Diagnostic reporting across static analysis rules requires uniform, deterministic string formatting to present actionable violation details to end users.
- Configuration management modules require human-readable inspection capabilities to display active settings and validation states.
- The codebase exhibits widespread reliance on the standard library formatting module across rule definitions and configuration settings to implement display traits.
- Adopting a single unified formatting contract prevents fragmentation across disparate string templating mechanisms and minimizes heap allocation overhead during lint passes.

## Problem Statement

Without a standardized text formatting contract across linter rules and configuration definitions, different rule implementations risk diverging in how violation messages and configuration structures are serialized, leading to inconsistent diagnostic output, redundant memory allocations, and fragmented error reporting across rule namespaces.

## Decision

- **R-D010C61A-001** MUST: Consumers MUST inspect the repository dependency manifest and resolution lock artifact to verify the active language toolchain version and standard library compatibility prior to introducing or modifying formatting trait implementations.

## Policy Block

In scope:

- Rule violation diagnostic definitions across all rule namespaces
- Settings and configuration inspection structures within the linter module

Out of scope:

- Machine-oriented data serialization protocols governed by external structured interchange schemas
- Internal abstract syntax tree node representations that do not surface in diagnostic or inspection outputs

## Rationale

- Standardizing on std::fmt across 42 files establishes a zero-allocation, composable formatting contract that integrates directly with the language core formatting macros.
- Implementing std::fmt::Display directly on violation types decouples diagnostic formatting logic from AST traversal and lint execution pipelines.
- Centralizing display logic around std::fmt::Formatter ensures consistent error messages across disparate rule namespaces without pulling in external string templating dependencies.

## Consequences

Positive:

- Ensures consistent diagnostic message formatting across all rule violations and configuration settings.
- Minimizes memory allocations during linting passes by formatting directly into destination buffers via std::fmt::Formatter.
- Provides native interoperability with standard formatting and logging infrastructure.

Negative:

- Requires boilerplate trait implementations for every newly declared violation type.
- Formatting errors or format string mismatches must be caught at compile time or through dedicated test passes.

## Alternatives

- Ad-hoc string generation using custom string serialization methods returning heap-allocated strings (rejected)
  Rejected because: Induces unnecessary heap allocations for every diagnostic and bypasses standard formatter buffer integration.
  When valid: Only in rapid prototyping where standard library trait compliance is not yet established.
- Third-party template rendering engines for rule diagnostic messages (rejected)
  Rejected because: Introduces external runtime dependencies, increased compilation overhead, and higher latency during static analysis runs.
  When valid: In applications requiring dynamic, runtime-configurable message localization without re-compilation.

## Risks

- Excessive or complex formatting logic inside std::fmt::Display implementations degrading lint execution throughput.
  Mitigation: Enforce lightweight formatting logic that delegates complex string manipulation to precomputed ast analysis phases.
  Owner: Static analysis rule engineering team
- Inconsistent diagnostic phrasing or formatting conventions across rule families.
  Mitigation: Maintain shared formatting conventions and automated snapshot testing for violation messages.
  Owner: Static analysis rule engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When implementing std::fmt::Display for violation structures, utilize positional formatting arguments within format strings to avoid unnecessary string copies.
- For configuration settings structures, coordinate std::fmt trait implementations with internal display macro helpers to maintain standardized key-value indentation.

## Continuation Context

Verify commands:

- Discover and execute the project primary compilation and test script to verify that all std::fmt trait implementations compile without warnings.
- Execute the project snapshot test suite to validate that diagnostic violation messages match expected output baselines.

Accept when:

- All rule violation types and targeted configuration structures successfully implement std::fmt::Display and compile without formatting errors.
- Snapshot test suites pass with identical diagnostic text output across all covered rule suites.

## Enforcement

- Verified by: Automated continuous integration checks validating compilation and trait implementation completeness.
- Verified by: Peer code reviews confirming compliance with std::fmt usage guidelines and absence of ad-hoc string allocations.
- Violation handling: Pull requests introducing rule violations without std::fmt::Display implementations will fail compilation or continuous integration gates.
- Violation handling: Code reviews will reject ad-hoc string concatenation methods in favor of standard formatter implementations.
- Exception process: Exceptions require documented approval from the static analysis architecture team, detailing technical justification where standard formatting traits are insufficient.
