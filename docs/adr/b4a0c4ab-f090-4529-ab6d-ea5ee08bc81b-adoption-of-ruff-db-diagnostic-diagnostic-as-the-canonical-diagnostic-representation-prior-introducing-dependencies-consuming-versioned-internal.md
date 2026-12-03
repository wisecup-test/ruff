---
version: 2
name: b4a0c4ab-f090-4529-ab6d-ea5ee08bc81b-adoption-of-ruff-db-diagnostic-diagnostic-as-the-canonical-diagnostic-representation-prior-introducing-dependencies-consuming-versioned-internal
description: "Adoption of ruff_db::diagnostic::Diagnostic as the Canonical Diagnostic Representation: Prior Introducing Dependencies Consuming Versioned Internal"
metadata:
  actual:
    adr_id: b4a0c4ab-f090-4529-ab6d-ea5ee08bc81b
    status: accepted
    candidate_group_id: a9483b15-c79b-4214-8bbc-31eb8502a212
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of ruff_db::diagnostic::Diagnostic as the Canonical Diagnostic Representation: Prior Introducing Dependencies Consuming Versioned Internal

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Static analysis rules, syntax tree checkers, configuration validators, and automated code repair subsystems require a consistent representation for violations.
- Multiple downstream consumers—including grouped terminal emitters, source-fixing engines, and snapshot assertion utilities—need unified access to violation ranges, rule identifiers, and remedial edits.
- Without a standardized diagnostic type across workspace modules, each analysis component would require bespoke serialization, sorting, and emission logic.

## Problem Statement

Decoupled static analysis components require a cohesive, shared abstraction to represent violations, attach safe and unsafe automated fixes, and format findings across multiple reporting styles without creating tight coupling between individual rules and presentation formatters.

## Decision

- **R-B4A0C4AB-001** MUST: Prior to introducing dependencies or consuming versioned internal libraries, developers MUST discover the project manifest and repository resolution artifact to verify the exact resolved version of internal and external workspace packages.

## Policy Block

In scope:

- All linter rule implementations producing source code violations.
- Fix generation and source modification transformers attaching edits to reported errors.
- Output formatters, message emitters, and snapshot test harnesses consuming diagnostic objects.
- Configuration and manifest linters reporting workspace diagnostics.

Out of scope:

- Low-level token stream lexing and AST parsing passes prior to diagnostic derivation.
- CLI environment setup and argument parsing routines that do not inspect code or configuration contents.

## Rationale

- Standardizing on ruff_db::diagnostic::Diagnostic across 5 distinct subsystem modules ensures architectural cohesion between rule detection, fix application, and message emission.
- Encapsulating source locations, violation identifiers, and repair instructions into a uniform data model simplifies snapshot testing and deterministic ordering.
- A common internal module representation prevents circular dependencies between presentation layers and analysis engines.

## Consequences

Positive:

- Establishes a single, strongly typed interface for violation identification, source mapping, and automated fix management.
- Decouples rule evaluation logic from rendering formats, enabling grouped emitters, snapshot testing, and interactive reporting to consume identical diagnostic payloads.
- Simplifies unit and snapshot test verification across linters by providing deterministic diagnostic ordering and standardized introspection methods.

Negative:

- Changes to the core ruff_db::diagnostic::Diagnostic schema require coordinated updates across all downstream consumers and rule implementations.
- In-memory retention of rich diagnostic structures across large codebases increases peak memory allocation during batch operations.

## Alternatives

- Ad-hoc per-rule error struct definitions and disjoint diagnostic representations across subsystems (rejected)
  Rejected because: Causes fragmented error reporting, duplicates emitter serialization logic, and prevents shared fix application pipelines.
  When valid: Valid only in small, standalone single-rule utilities that do not participate in multi-rule analysis or automated fix workflows.
- Direct terminal printing and logging during rule traversal without an intermediary diagnostic data structure (rejected)
  Rejected because: Prevents structured batching, sorting, suppression management, grouped emission, and programmatic remediation.
  When valid: Valid only for internal emergency tracing and fatal panics where the engine runtime cannot proceed.

## Risks

- Schema modifications to the core diagnostic type may cause widespread compilation failures across numerous rule packages.
  Mitigation: Maintain strict semantic versioning and modular accessor interfaces on the diagnostic structure to minimize breaking changes across rules.
  Owner: engineering team
- Accumulating large volumes of structured diagnostic objects in memory can lead to elevated footprint during analysis of broad source trees.
  Mitigation: Employ arena allocators, compact string representations, and lazy fix computation to limit resource utilization during large-scale runs.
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
- Implementers must construct diagnostic instances using the appropriate source range and file context before setting safe or unsafe fix transformations.
- Rule validation tests should leverage dedicated assertion helpers that compare emitted diagnostic streams against expected rule metadata and source markers.

## Continuation Context

Verify commands:

- Discover and execute the project test runner commands from repository configuration to run all diagnostic unit and integration test suites.
- Discover and run the project static analysis and linting verification commands to validate compliance across rule packages.

Accept when:

- All unit, integration, and snapshot tests pass across all rule and diagnostic emitter modules when executed via discovered project test suites.
- New and modified analysis rules construct and emit ruff_db::diagnostic::Diagnostic instances matching canonical schema expectations without type divergence.
- Fix generation routines successfully attach structured edits to ruff_db::diagnostic::Diagnostic records that resolve safely when applied to target sources.

## Enforcement

- Verified by: Continuous integration test suite executions ensuring all rules produce canonical diagnostic instances.
- Verified by: Static type checking validating that rule engines and emitters strictly interface via ruff_db::diagnostic::Diagnostic contracts.
- Verified by: Peer code reviews on all modifications affecting diagnostic data models or fix generation APIs.
- Violation handling: Pull requests introducing custom error structs in place of the canonical diagnostic model will be blocked during code review.
- Violation handling: CI test failures on diagnostic schema divergence or serialization contract violations prevent merging.
- Exception process: Architectural review must approve any alternative diagnostic structure that bypasses the central diagnostic model.
- Exception process: Temporary deviations must be documented in code comments detailing why the canonical diagnostic representation is insufficient.
