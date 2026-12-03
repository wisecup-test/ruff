---
version: 2
name: 4364382a-a72b-4928-bba9-4795e7f569e3-ruff-python-ast-pythonversion-centralized-target-version-module-adoption-rule-implementations-semantic-analysis-checkers-requiring
description: "ruff_python_ast::PythonVersion Centralized Target Version Module Adoption: Rule Implementations Semantic Analysis Checkers Requiring"
metadata:
  actual:
    adr_id: 4364382a-a72b-4928-bba9-4795e7f569e3
    status: accepted
    candidate_group_id: c42d91c7-5b3c-4af5-9c18-a8ebde635a9d
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# ruff_python_ast::PythonVersion Centralized Target Version Module Adoption: Rule Implementations Semantic Analysis Checkers Requiring

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/checkers/**`
- `src/rules/**`

## Context

- Lint rules across multiple linter suites conditionally alter diagnostics or behavior depending on the target language version of inspected files.
- Dispersed and unstandardized version checks lead to fragmentation, maintenance overhead, and subtle inconsistencies across rules.
- A shared module provides a strongly typed enumeration representing supported target versions, enabling uniform version gating throughout the linter architecture.

## Problem Statement

Without a unified, type-safe target version abstraction, separate lint rule submodules risk implementing divergent version-checking logic, using ad-hoc numeric or string comparisons that are prone to drift and regression.

## Decision

- **R-4364382A-001** MUST: All rule implementations and semantic analysis checkers requiring target language runtime version gating MUST adopt ruff_python_ast::PythonVersion as the single authoritative source of version identification.

## Policy Block

In scope:

- Static analysis rule implementations requiring conditional behavior based on target language runtime versions.
- Test harness modules validating rule behavior across different target language version configurations.

Out of scope:

- Syntax-independent rules that operate universally without regard to language runtime capabilities.
- External integration tests that interact strictly via published process interfaces without direct AST module linkage.

## Rationale

- Evidence from 36 files across various rule categories demonstrates unanimous reliance on ruff_python_ast::PythonVersion for version dispatch and testing.
- Adopting a strongly typed enum centralizes language evolution knowledge within the AST layer, reducing error surface across rule implementations.
- Using the shared enum inside testing utilities simplifies snapshot and matrix testing across supported target runtime versions.

## Consequences

Positive:

- Enforces consistent, compile-time verified version dispatch across all rule submodules.
- Centralizes language version evolution knowledge within the AST core module.
- Standardizes test parameterization across multiple target runtime configurations.

Negative:

- Rule modules become tightly coupled to the internal AST module interface.
- Adding support for new language versions requires coordinated updates across consuming modules with exhaustive matches.

## Alternatives

- Decentralized version comparisons using primitive tuple or integer representations in individual rule modules (rejected)
  Rejected because: Increases risk of inconsistent version comparisons, duplicate logic, and lack of compile-time type safety across rule implementations.
  When valid: Valid only in standalone, single-file scripts with no shared library dependencies.
- Dynamic runtime string parsing of target versions on each rule evaluation pass (rejected)
  Rejected because: Introduces parsing latency during lint passes and eliminates compile-time validation of version semantics.
  When valid: Valid when target versions are arbitrary, open-ended strings unknown at compilation time.

## Risks

- Introduction of a new target version variant requires coordinated updates across exhaustive pattern matches in all consuming rule modules.
  Mitigation: Provide helper methods on the central version type for common version threshold queries, minimizing exhaustive matching.
  Owner: engineering team
- Inconsistent version resolution if test suites and production checkers resolve default versions differently.
  Mitigation: Enforce consistent default version resolution via centralized configuration builders.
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
- Engineers introducing new language-version-sensitive lint rules should expose configuration parameters through the central settings structures that accept the shared version type.
- Differential test snapshots should be organized by executing the test harness with varied target version settings across supported language iterations.

## Continuation Context

Verify commands:

- Discover and execute the repository test suite for lint rules to verify target version gating behaviors.
- Run the project static analysis and type verification checks to confirm all rule modules adhere to the shared version contract.

Accept when:

- All version-gated rule modules compile and execute tests successfully against configured target version variants without type discrepancies.
- Snapshot tests evaluating version-specific diagnostics converge with expected diagnostic outputs across all tested language variants.

## Enforcement

- Verified by: Automated compiler type checks verifying exhaustive handling of version types.
- Verified by: Continuous integration test runs executing version-parameterized test suites.
- Verified by: Peer code review for all new or modified rule modules.
- Violation handling: Pull requests introducing raw or ad-hoc version representations will fail code review and build validation.
- Violation handling: Violations detected in existing rules must be refactored to use the central version abstraction before merging.
- Exception process: Exceptions must be submitted via architectural review with documented justification demonstrating why the centralized version abstraction is insufficient.
