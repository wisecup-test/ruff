---
version: 2
name: 9b2539e3-6d2f-4af9-8c9a-fe9ab6e5b3db-ruff-diagnostics-diagnostic-edit-and-fix-domain-model-consumers-identify-repository-dependency-manifest-verify
description: "ruff_diagnostics Diagnostic Edit and Fix Domain Model: Consumers Identify Repository Dependency Manifest Verify"
metadata:
  actual:
    adr_id: 9b2539e3-6d2f-4af9-8c9a-fe9ab6e5b3db
    status: accepted
    candidate_group_id: d5f83fa4-36be-4346-ba1a-bf016d1b2285
    evidence:
      source: deep
  scope:
    root: crates/ruff_diagnostics
    paths:
      - src/**
---

# ruff_diagnostics Diagnostic Edit and Fix Domain Model: Consumers Identify Repository Dependency Manifest Verify

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_diagnostics`

Applies to:
- `src/**`

## Context

- Diagnostic reporting and automated code fixing require a predictable abstraction for modifying source text without corruption.
- Direct string manipulation across distinct lint rules introduces subtle offset discrepancies and conflicting transformations.
- Automated fixes require explicit categorization into safe and unsafe operations to support autonomous or user-guided code repair.

## Problem Statement

Linter diagnostics need to propose precise, reproducible source code modifications while cleanly distinguishing between completely safe automated fixes and potentially dangerous modifications that require human review. Without a centralized domain model for edits and fixes, individual rules risk emitting inconsistent, conflicting, or corrupting text transformations.

## Decision

- **R-9B2539E3-001** MUST: Consumers MUST identify the repository dependency manifest and verify the exact resolved version recorded in the active lock or resolution artifact before introducing or updating module dependencies.

## Policy Block

In scope:

- All diagnostic rule implementations that propose code fixes or transformations.
- Internal modules responsible for source mapping, edit representation, and fix execution.

Out of scope:

- Diagnostic rule implementations that only emit informational messages without proposing code mutations.
- External output formatting layers that render diagnostic summaries without altering source buffers.

## Rationale

- Using derive-backed immutable value objects ensures diagnostic edits can be compared, sorted, and validated deterministically.
- Exposing distinct safe and unsafe fix construction APIs guarantees that automation engines never apply high-risk transformations without explicit operator consent.
- Decoupling the transformation domain model from specific diagnostic rules centralizes offset validation and collision prevention logic.

## Consequences

Positive:

- Enforces deterministic ordering and boundary validation of code modifications across all diagnostic rules.
- Provides clear boundaries between safe automated refactorings and unsafe manual-review changes.
- Enables reusable source mapping across diagnostic transformation pipelines.

Negative:

- Requires upstream diagnostic rules to adhere strictly to structured edit factories rather than constructing raw string substitutions.
- Requires explicit sorting and conflict resolution when multiple diagnostics propose overlapping edits on the same source range.

## Alternatives

- Direct in-place string manipulation and ad-hoc slicing in lint rules (rejected)
  Rejected because: Causes tight coupling between lint inspection and string mutation, leading to race conditions and inconsistent fix applicability.
  When valid: Only acceptable in standalone one-off script execution without diagnostic reporting.
- Untyped fix generation without safe or unsafe categorization (rejected)
  Rejected because: Prevents downstream tooling from distinguishing between automated non-breaking changes and hazardous transformations requiring human intervention.
  When valid: Acceptable in prototyping environments where fixes are never applied autonomously.

## Risks

- Conflicting or overlapping edits from distinct diagnostics could lead to invalid syntax if applied simultaneously without validation.
  Mitigation: Apply strict positional ordering and overlap detection routines before applying multiple edits to a single source document.
  Owner: engineering team
- Incorrect classification of an unsafe transformation as a safe edit could lead to unintended semantic changes in analyzed code.
  Mitigation: Establish comprehensive test suites and clear classification guidelines distinguishing safe fixes from unsafe fixes.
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
- Ensure all new code modification contracts derive standard value traits to enable reliable comparison and sorting across source offsets.
- Structure diagnostic fixes using designated safe or unsafe constructor contracts before submitting to the diagnostic reporter.

## Continuation Context

Verify commands:

- Discover and execute the project test runner to validate domain modeling contracts and transformation suites.
- Discover and run repository lint and static analysis verification scripts across diagnostic modules.

Accept when:

- All diagnostic edit and fix implementations conform to the domain model contracts with explicit safety categorization.
- Static verification and test suites pass with zero unregistered transformation structures.

## Enforcement

- Verified by: Automated test suites validating diagnostic edit ranges and source mapping contracts.
- Verified by: Repository static analysis and architecture review during pull request evaluation.
- Violation handling: Compilation failure on incompatible domain model contract usage.
- Violation handling: Pull request rejection for diagnostic rules circumventing safe and unsafe edit abstractions.
- Exception process: Deviations require approval from core engine maintainers and must be documented in diagnostic architecture review records.
- Exception process: Any exception must supply a formal rationale explaining why derive-backed transformation primitives cannot model the domain entity.
