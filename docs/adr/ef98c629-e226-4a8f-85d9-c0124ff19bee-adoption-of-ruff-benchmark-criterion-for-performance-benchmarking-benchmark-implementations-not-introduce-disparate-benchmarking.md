---
version: 2
name: ef98c629-e226-4a8f-85d9-c0124ff19bee-adoption-of-ruff-benchmark-criterion-for-performance-benchmarking-benchmark-implementations-not-introduce-disparate-benchmarking
description: "Adoption of ruff_benchmark::criterion for Performance Benchmarking: Benchmark Implementations Not Introduce Disparate Benchmarking"
metadata:
  actual:
    adr_id: ef98c629-e226-4a8f-85d9-c0124ff19bee
    status: accepted
    candidate_group_id: 28de9da9-ff12-4375-8fb6-4251e1b55af2
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of ruff_benchmark::criterion for Performance Benchmarking: Benchmark Implementations Not Introduce Disparate Benchmarking

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_benchmark`

Applies to:
- `benches/**`

## Context

- Multiple compiler subsystems including lexical analysis, parsing, linting, and type analysis require rigorous performance regression benchmarking.
- Direct dependency on disparate or external benchmarking frameworks in every individual benchmark suite risks configuration drift and uncoordinated measurement parameters.
- The codebase establishes ruff_benchmark::criterion as the central module coordinating performance benchmarks across workspace components.

## Problem Statement

Performance regressions in compiler subroutines require consistent, statistically rigorous measurement; without a shared module abstraction, disparate benchmark setups create configuration divergence, measurement variance, and duplicate harness scaffolding across the codebase.

## Decision

- **R-EF98C629-001** MUST_NOT: Benchmark implementations MUST NOT introduce disparate benchmarking harnesses or uncoordinated manual timing mechanisms outside the established ruff_benchmark::criterion abstraction.

## Policy Block

In scope:

- All performance benchmark suites covering workspace compiler and linter components.
- Performance regression monitoring for lexical analysis, parsing, linting, and type checking modules.

Out of scope:

- Standard unit and integration test suites that validate functional correctness rather than throughput or latency.
- Documentation examples and non-benchmark exploratory scripts.

## Rationale

- Centralizing benchmark integration through ruff_benchmark::criterion guarantees consistent measurement configurations and statistical analysis across disparate compiler subsystems.
- Evidence from lexer, parser, linter, and type analysis suites confirms that a uniform module abstraction cleanly decouples compiler subroutines from lower-level benchmark runner mechanics.
- Standardizing on a shared harness prevents drift in benchmark harness parameters and reduces boilerplate across performance regression test suites.

## Consequences

Positive:

- Unified statistical timing methodology and consistent reporting format across all core compiler modules.
- Reduced boilerplate and duplicate benchmark setup code across subsystem performance suites.
- Easier system-wide updates to benchmarking configurations and profiling integration.

Negative:

- Couples all subsystem benchmark implementations to the shared internal harness module.
- Individual benchmark suites cannot independently introduce incompatible benchmarking frameworks without centralized coordination.

## Alternatives

- Directly importing external benchmarking libraries independently within each subsystem benchmark suite (rejected)
  Rejected because: Leads to fragmented benchmark configurations, inconsistent measurement criteria, and duplicated setup logic across crates.
  When valid: When individual crates operate in separate repositories with distinct release and performance tooling requirements.
- Relying on ad-hoc manual execution timing loops and simple assertion checks (rejected)
  Rejected because: Lacks statistical significance, warm-up iteration handling, and outlier filtering needed for reliable compiler performance tracking.
  When valid: When conducting exploratory, single-run manual debugging rather than continuous regression monitoring.

## Risks

- Breaking changes or divergence in the underlying benchmarking library could impact all subsystem benchmarks simultaneously.
  Mitigation: Strict lock-version verification and isolation of harness-specific APIs within the internal module interface.
  Owner: engineering team
- Subsystem-specific benchmark requirements may be constrained by a centralized harness interface.
  Mitigation: Allow extension points and optional parameter configuration tables within the shared benchmark module.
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
- Benchmark routines should isolate setup operations from measured execution loops using the benchmarking harness primitives.
- Subsystem state and input fixtures must be pre-allocated where appropriate to avoid measuring fixture initialization overhead.

## Continuation Context

Verify commands:

- Discover the workspace dependency manifest and execute the configured benchmark verification target.
- Inspect the workspace configuration to execute statistical benchmark validations across all registered suites.

Accept when:

- All benchmark suites compile successfully against the unified benchmarking module.
- Benchmark execution runs to completion with statistical timing reports generated without harness-level failures.

## Enforcement

- Verified by: Continuous integration automated benchmark compilation and execution checks.
- Verified by: Pull request code reviews verifying benchmark suites import the authorized shared harness.
- Violation handling: Pull requests introducing direct external benchmarking dependencies or manual timing loops will be blocked.
- Violation handling: Flagged benchmark implementations must be refactored to use the shared harness module prior to merge.
- Exception process: Exceptions for specialized hardware profiling or non-standard metric collection require review and approval from architectural maintainers.
