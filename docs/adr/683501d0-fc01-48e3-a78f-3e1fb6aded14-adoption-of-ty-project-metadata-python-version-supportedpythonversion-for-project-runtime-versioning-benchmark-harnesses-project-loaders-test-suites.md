---
version: 2
name: 683501d0-fc01-48e3-a78f-3e1fb6aded14-adoption-of-ty-project-metadata-python-version-supportedpythonversion-for-project-runtime-versioning-benchmark-harnesses-project-loaders-test-suites
description: "Adoption of ty_project::metadata::python_version::SupportedPythonVersion for Project Runtime Versioning: Benchmark Harnesses Project Loaders Test Suites"
metadata:
  actual:
    adr_id: 683501d0-fc01-48e3-a78f-3e1fb6aded14
    status: accepted
    candidate_group_id: 484a43bc-1de8-42f6-baf0-6efae46ce8d2
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
      - src/**
---

# Adoption of ty_project::metadata::python_version::SupportedPythonVersion for Project Runtime Versioning: Benchmark Harnesses Project Loaders Test Suites

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_benchmark`

Applies to:
- `benches/**`
- `src/**`

## Context

- Project analysis, benchmarking, and real-world test harnesses require target language version metadata to evaluate syntax, module resolution, and diagnostic correctness across varying runtime targets.
- Defining runtime configurations using primitive data types introduces parsing divergence, invalid state representations, and redundant validation logic across test suites.
- Codebase analysis reveals consistent usage of shared domain types from ty_project::metadata::python_version::SupportedPythonVersion and associated path types across benchmark harnesses and project test runners.

## Problem Statement

Inconsistent or primitive representation of target runtime versions across benchmarking and analysis harnesses leads to divergent parsing, fragile test setup, and invalid runtime environment configurations. The codebase requires a single source of truth for runtime version modeling and project metadata that guarantees semantic validity across all execution and measurement harnesses.

## Decision

- **R-683501D0-001** MUST: All benchmark harnesses, project loaders, and test suites requiring target language version representation MUST use ty_project::metadata::python_version::SupportedPythonVersion rather than primitive strings, raw integers, or local enum definitions.

## Policy Block

In scope:

- Benchmarking suites, module resolution harnesses, and project configuration runners that specify target language runtime environments.
- Workspace modules that load, deserialize, or validate project metadata.

Out of scope:

- Modules operating strictly on raw source text without semantic runtime version constraints.
- External third-party tool invocations that do not consume internal project metadata representations.

## Rationale

- Centralizing target runtime version definitions in ty_project::metadata::python_version::SupportedPythonVersion guarantees that benchmark suites and real-world test cases adhere strictly to supported language capabilities.
- Using typed metadata constructs such as SupportedPythonVersion and RelativePathBuf eliminates class-of-errors associated with stringly-typed configuration and path handling across execution harnesses.
- Consistency between benchmark environments and analysis engines ensures performance measurements accurately reflect production evaluation behavior.

## Consequences

Positive:

- Eliminates parsing discrepancies and invalid language version states across benchmarks and real-world project harnesses.
- Establishes a unified domain model where changes to supported runtime versions propagate consistently to all dependent benchmarking and testing components.
- Provides compile-time guarantees preventing invalid path and version specifications.

Negative:

- Couples benchmark test harnesses directly to internal workspace domain modules and their metadata abstractions.
- Modifications to internal metadata structures require corresponding updates across all dependent benchmark suites.

## Alternatives

- Primitive string and integer version representations in test configurations (rejected)
  Rejected because: Permits invalid version configurations, duplicates parsing logic across suites, and fails to enforce supported language boundaries at compile time.
  When valid: Lightweight isolated unit tests that mock raw text input without executing language analysis pipelines.
- Decoupled standalone version enumeration within benchmark crates (rejected)
  Rejected because: Creates synchronization overhead and divergence risks between benchmark runner definitions and core workspace language support.
  When valid: Third-party benchmarking harnesses that must run independent of the primary workspace source tree.

## Risks

- Breaking changes in ty_project metadata schemas can disrupt benchmark execution and resolution testing.
  Mitigation: Maintain strict backward compatibility in metadata serialization contracts and verify consumer modules through repository test suites.
  Owner: engineering team
- Benchmark fixtures could experience compilation failures when new language targets are added without corresponding benchmark project configurations.
  Mitigation: Ensure default fallback handling or explicit diagnostic validation when registering new supported versions.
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
- Import SupportedPythonVersion from ty_project::metadata::python_version when declaring test project targets or initializing analysis configurations.
- Combine RelativePathBuf with workspace discovery routines to ensure cross-platform path consistency across all project fixtures.

## Continuation Context

Verify commands:

- Discover the project build and benchmark runner scripts from the repository manifest, then execute the benchmark suite to verify typed metadata compatibility.
- Execute repository static analysis and type verification tasks using the project build system to ensure all references to SupportedPythonVersion conform to type signatures.

Accept when:

- All benchmark harnesses and project test runners compile without type errors using ty_project::metadata::python_version::SupportedPythonVersion.
- Benchmark execution completes successfully and validates target environment constraints without runtime parsing failures.

## Enforcement

- Verified by: Continuous integration test execution and automated compile-time type verification.
- Verified by: Pull request code reviews examining imports in benchmark and project configuration modules.
- Violation handling: Pull requests introducing raw string or integer version comparisons in benchmark configurations will be blocked during code review.
- Violation handling: Compilation or test failures in continuous integration pipelines will prevent merging non-compliant changes.
- Exception process: Submit an architectural proposal detailing why raw version manipulation is strictly necessary, subject to engineering lead approval.
