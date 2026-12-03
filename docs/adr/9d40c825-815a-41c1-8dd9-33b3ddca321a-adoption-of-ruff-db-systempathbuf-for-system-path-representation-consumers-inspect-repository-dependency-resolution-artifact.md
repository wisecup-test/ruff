---
version: 2
name: 9d40c825-815a-41c1-8dd9-33b3ddca321a-adoption-of-ruff-db-systempathbuf-for-system-path-representation-consumers-inspect-repository-dependency-resolution-artifact
description: "Adoption of ruff_db SystemPathBuf for System Path Representation: Consumers Inspect Repository Dependency Resolution Artifact"
metadata:
  actual:
    adr_id: 9d40c825-815a-41c1-8dd9-33b3ddca321a
    status: accepted
    candidate_group_id: b4e2bc25-068c-433e-9572-2facf9700322
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/server/api/**
---

# Adoption of ruff_db SystemPathBuf for System Path Representation: Consumers Inspect Repository Dependency Resolution Artifact

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/document/**`
- `src/server/api/**`

## Context

- Language server subsystems must accurately map document ranges, convert protocol URIs, and report diagnostics across system and vendored files.
- Inconsistent path representations between language server handlers and internal compiler database queries risk incorrect file resolution and invalid cache keys.
- Multiple modules across document range resolution and diagnostic APIs standardize on ruff_db system path types.

## Problem Statement

Handling file system paths using heterogeneous types or raw strings across language server components leads to path normalization errors, invalid cache hits in compiler database queries, and inconsistent protocol URI generation.

## Decision

- **R-9D40C825-001** MUST: Consumers MUST inspect the repository dependency resolution artifact to determine and verify the exact resolved version of the database library before implementing or updating path handling interfaces.

## Policy Block

In scope:

- Language server modules handling document range calculations.
- Diagnostic reporting and error publishing interfaces.
- Subsystems interfacing with compiler database file and source abstractions.

Out of scope:

- Isolated external protocol definitions with strict third-party data contracts.
- Platform-specific low-level process spawning utilities completely outside compiler analysis.

## Rationale

- Standardizing on ruff_db::system::SystemPathBuf ensures interoperability with database source tracking and text indexing capabilities.
- Type safety prevents unvalidated path strings from propagating into core diagnostic and document resolution pipelines.
- Centralizing path representation guarantees consistent behavior across differing platforms and environments.

## Consequences

Positive:

- Enforces consistent path normalization and representation across language server document handling and diagnostics.
- Seamlessly integrates file references with database queries, source text lookups, and range calculations.
- Prevents subtle path resolution bugs stemming from mismatched operating system representations.

Negative:

- Couples language server subsystems directly to the internal database crate type system.
- Requires explicit conversion steps when interoperating with foreign protocol types.

## Alternatives

- Standard library path abstractions directly in language server endpoints (rejected)
  Rejected because: Lacks built-in integration with compiler database path normalization, virtualized file systems, and source tracking abstractions.
  When valid: Stand-alone command-line utilities operating independently of compiler database state.
- Raw string path representations across document and diagnostics interfaces (rejected)
  Rejected because: Eliminates compile-time type safety and increases the risk of unnormalized paths and malformed URI conversions.
  When valid: Never valid within language server and compiler database boundaries.

## Risks

- Tight coupling to internal database path types complicates integration with third-party protocol models.
  Mitigation: Provide centralized converter helpers between protocol URIs and database system path abstractions to isolate conversion logic.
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
- Ensure that conversions between protocol URI types and system path buffers use centralized conversion helpers.
- Propagate path resolution failures to structured logging facilities with context details.

## Continuation Context

Verify commands:

- Discover and execute the project verification pipeline to confirm all module compilation and type check requirements are satisfied.
- Execute the project test harness covering document range and diagnostic modules to verify path resolution behavior.

Accept when:

- The project build and verification pipeline succeeds without type errors or lint warnings regarding path abstractions.
- All automated tests covering document range resolution and diagnostics pass with correct SystemPathBuf handling.

## Enforcement

- Verified by: Automated static analysis and type checks within continuous integration pipelines.
- Verified by: Peer code review verifying adherence to database path abstractions.
- Violation handling: Static analysis failures during pipeline execution block merging.
- Violation handling: Code review rejection with instructions to adopt ruff_db system path primitives.
- Exception process: Submit an architecture variance proposal outlining why database-managed system path types cannot fulfill the subsystem requirements.
- Exception process: Obtain approval from architecture maintainers before introducing external path types across database boundaries.
