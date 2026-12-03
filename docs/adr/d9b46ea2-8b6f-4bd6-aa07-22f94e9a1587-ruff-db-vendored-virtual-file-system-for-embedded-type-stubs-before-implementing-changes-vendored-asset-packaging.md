---
version: 2
name: d9b46ea2-8b6f-4bd6-aa07-22f94e9a1587-ruff-db-vendored-virtual-file-system-for-embedded-type-stubs-before-implementing-changes-vendored-asset-packaging
description: "ruff_db::vendored Virtual File System for Embedded Type Stubs: Before Implementing Changes Vendored Asset Packaging"
metadata:
  actual:
    adr_id: d9b46ea2-8b6f-4bd6-aa07-22f94e9a1587
    status: accepted
    candidate_group_id: 7bb021f0-3bbd-439f-958b-58cc73684f4e
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - build.rs
      - src/**
---

# ruff_db::vendored Virtual File System for Embedded Type Stubs: Before Implementing Changes Vendored Asset Packaging

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `build.rs`
- `src/**`

## Context

- Vendored static assets such as standard library type definitions must be accessible at runtime across arbitrary host environments without assuming external directory layouts.
- Host filesystem queries during type analysis introduce input/output overhead and non-deterministic behavior when files are altered or missing.
- The project utilizes build-time asset compression combined with an in-memory virtual file system abstraction to distribute immutable type stubs.
- The internal ruff_db::vendored module defines contract abstractions for queryable vendored paths and virtual directories.

## Problem Statement

Distributing and resolving vendored standard library type definitions across diverse development and production environments requires deterministic, hermetic, and high-performance access. Relying on physical filesystem paths at runtime risks file resolution failures, environmental variance, and I/O latency during semantic analysis.

## Decision

- **R-D9B46EA2-001** MUST: Before implementing changes to vendored asset packaging or compression dependencies, developers MUST discover the dependency lock artifact in the project repository and verify that all referenced compression and filesystem interfaces match the exact locked dependency versions.

## Policy Block

In scope:

- Packages responsible for bundling and resolving vendored standard library type stubs.
- In-memory virtual filesystem abstractions representing embedded static assets.

Out of scope:

- User project source files located on the host filesystem.
- Dynamic user workspace package resolution and configuration loading.

## Rationale

- Embedding vendored stubs into binary byte constants at build time guarantees that the analysis engine operates hermetically without relying on external filesystem layout or environment variables.
- Exposing embedded stubs via ruff_db::vendored::VendoredFileSystem and ruff_db::vendored::VendoredPath standardizes virtual file traversal and metadata queries across the analysis database.
- Synchronized lazy initialization of the virtual filesystem prevents startup penalties and ensures thread-safe, single-instance memory utilization.

## Consequences

Positive:

- Deterministic and hermetic execution without runtime dependencies on external standard library stub files.
- Sub-millisecond memory-based metadata and content retrieval for vendored type definitions.
- Strong type safety and UTF-8 path validation guaranteed by ruff_db::vendored::VendoredPath.

Negative:

- Increased binary executable footprint resulting from embedded compressed archive bytes.
- Build phase execution overhead incurred by compressing stub hierarchies during compilation.

## Alternatives

- Runtime host filesystem traversal of external stub directories (rejected)
  Rejected because: Introduces external file dependency risks, non-hermetic execution, and repeated disk I/O latency during type resolution.
  When valid: Valid only during isolated local development workflows where stubs are rapidly modified without recompilation.
- Uncompressed static byte arrays for each individual stub file (rejected)
  Rejected because: Significantly inflates compiled binary size and complicates hierarchical directory traversal and metadata inspection.
  When valid: Valid when embedding a single, small configuration file or isolated static asset.

## Risks

- Discrepancies between source vendored stubs and the build-time compressed virtual file system index
  Mitigation: Automated regression tests walk the physical vendored directory and assert that every path and file type matches entries in ruff_db::vendored::VendoredFileSystem.
  Owner: Core Architecture Team
- Excessive memory consumption if multiple virtual file system instances are allocated across threads
  Mitigation: Mandate lazy static singletons using synchronization primitives to ensure only one virtual filesystem instance exists per process.
  Owner: Core Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Structure the build script to iterate through the vendored stubs directory, normalize file paths, and emit a compressed archive into the compiler output directory.
- Expose the virtual file system instance through a public accessor function returning a reference backed by thread-safe lazy synchronization.

## Continuation Context

Verify commands:

- Discover and run the project test execution script targeting the vendored asset crate.
- Execute the workspace validation suite to verify virtual filesystem consistency tests pass.

Accept when:

- All unit tests verifying archive decompression and stub path existence pass without failure.
- Directory traversal tests demonstrate full bidirectional parity between physical vendor assets and ruff_db::vendored::VendoredFileSystem entries.

## Enforcement

- Verified by: Automated continuous integration test suites executing unit and integration verification scripts.
- Verified by: Architectural and code review of changes to build scripts and vendoring crate interfaces.
- Violation handling: Pull requests attempting direct host filesystem reads for vendored stubs will be blocked.
- Violation handling: Build failures triggered if generated archives diverge from test assertions.
- Exception process: Exceptions require documented justification and sign-off from the core architecture team.
