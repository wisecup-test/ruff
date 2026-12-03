---
version: 2
name: a70c78b7-72f7-46da-9a5c-89f9a5ca62fd-adoption-of-ty-project-metadata-for-project-configuration-modeling-components-requiring-target-language-versioning-workspace
description: "Adoption of ty_project::metadata for Project Configuration Modeling: Components Requiring Target Language Versioning Workspace"
metadata:
  actual:
    adr_id: a70c78b7-72f7-46da-9a5c-89f9a5ca62fd
    status: accepted
    candidate_group_id: 27b46b3b-a5e0-4214-b5d5-ae6a6267a4df
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# Adoption of ty_project::metadata for Project Configuration Modeling: Components Requiring Target Language Versioning Workspace

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_benchmark`

Applies to:
- `benches/**`

## Context

- Performance evaluation harnesses and resolution subsystems require consistent representations of target runtime versions and project paths to mirror production behavior.
- The internal ty_project::metadata module centralizes domain representations including SupportedPythonVersion and RelativePathBuf across benchmark and execution boundaries.
- Direct primitive strings or unvalidated path representations lead to semantic drift and invalid benchmark conditions across testing environments.

## Problem Statement

Without centralized project metadata abstractions, different workspace subsystems and performance benchmarks risk defining divergent representations of target runtime versions and relative filesystem paths, degrading type safety and introducing behavioral discrepancies between testing harnesses and production pipelines.

## Decision

- **R-A70C78B7-001** MUST: Components requiring target language versioning or workspace-relative path representation MUST use ty_project::metadata types, including SupportedPythonVersion and RelativePathBuf, rather than raw primitive string or path types.

## Policy Block

In scope:

- All workspace components, benchmarks, and resolution engines handling project configuration, target language versions, or workspace-relative filesystem paths.

Out of scope:

- External-facing client communication layers or raw serialization boundaries operating outside the internal domain model.

Exceptions:

- **EXC-001** Interfacing with raw command-line arguments or foreign system interfaces prior to domain parsing.
  Approval: Core maintainer sign-off
  Documentation: Inline architectural comment detailing the external boundary conversion

## Rationale

- Adopting ty_project::metadata establishes a single canonical source of truth for project configuration semantics across evaluation and operational modules.
- Utilizing specialized domain models such as RelativePathBuf and SupportedPythonVersion prevents invalid path states and version misinterpretations at compile time.
- Evidence across multiple evaluation modules confirms deliberate reuse of internal workspace metadata structures rather than ad-hoc localized types.

## Consequences

Positive:

- Enforces strict compile-time validation for target runtime versions and project relative path semantics across harnesses.
- Prevents drift between performance measurement environments and actual type-checking runtime execution.
- Eliminates redundant path normalization and version parsing across resolution modules.

Negative:

- Consumers incur coupling to the internal ty_project module interface, requiring updates when metadata APIs evolve.
- Evaluation harnesses must construct formal domain types rather than lightweight raw literals.

## Alternatives

- Raw primitive representations for paths and runtime target versions (rejected)
  Rejected because: Permits invalid relative paths and unvalidated version strings across module boundaries, increasing runtime error rates and eliminating compile-time invariants.
  When valid: Acceptable only in external boundary deserialization before domain boundary ingestion.
- Per-subsystem localized metadata domain definitions (rejected)
  Rejected because: Introduces schema drift and redundant conversions between evaluation harnesses and core resolution engines.
  When valid: Acceptable when decoupling external consumers that must not depend on internal workspace modules.

## Risks

- Breaking API changes in ty_project::metadata propagate across all dependent benchmark harnesses and analysis engines.
  Mitigation: Maintain clean public API boundaries within the metadata crate and apply semantic versioning across internal dependencies.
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
- Construct RelativePathBuf instances through canonical validation constructors rather than direct string slicing or platform path conversions.
- Initialize SupportedPythonVersion using domain constructors that guarantee valid version semantics before executing resolution pipelines.

## Continuation Context

Verify commands:

- Discover and execute the repository compilation checks across all benchmark and library targets to verify domain type compliance.
- Discover and run repository static analysis suites to confirm no unvalidated path or target version primitives bypass the domain model.

Accept when:

- All metadata-consuming benchmarks and resolution modules compile against ty_project::metadata types without type conversion errors.
- Static analysis and verification suites pass without detecting ad-hoc path or target version representations in evaluation harnesses.

## Enforcement

- Verified by: Automated static verification and compiler checks in the continuous integration pipeline.
- Verified by: Peer architectural code review enforcing domain model usage across workspace crates.
- Violation handling: Build failures triggered by type mismatches when raw primitive types are supplied.
- Violation handling: Rejection of pull requests introducing localized or unvalidated path and target version structures.
- Exception process: Submit an architectural waiver detailing why domain metadata types cannot be utilized.
- Exception process: Obtain approval from module maintainers and document the conversion boundary explicitly.
