---
version: 2
name: f7dbe745-6b73-40c0-a890-464ac2e7361c-adoption-of-zip-for-build-time-archive-compression-before-implementing-updating-archive-packaging-routines
description: "Adoption of zip for Build-Time Archive Compression: Before Implementing Updating Archive Packaging Routines"
metadata:
  actual:
    adr_id: f7dbe745-6b73-40c0-a890-464ac2e7361c
    status: accepted
    candidate_group_id: ff079ec3-8d71-4f1a-a2e8-40d818eb5a52
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
---

# Adoption of zip for Build-Time Archive Compression: Before Implementing Updating Archive Packaging Routines

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `**` (whole root)

## Context

- The project requires packaging and distributing vendored assets during build time.
- Compression is applied to vendored distribution bundles to minimize distribution artifact footprint.
- Standard filesystem and path handling primitives are combined with the zip library to structure output archives within the designated build environment directory.

## Problem Statement

Vendored assets must be packaged and compressed at build time into standard distribution archives without polluting the source tree or creating cross-platform archive path discrepancies.

## Decision

- **R-F7DBE745-001** MUST: Before implementing or updating archive packaging routines, the consumer MUST inspect the repository dependency resolution lock artifact to identify and verify the exact resolved version of the zip library.

## Policy Block

In scope:

- Build-time asset packaging and archive creation for vendored components.

Out of scope:

- Runtime archive processing within consumer application binaries.
- Test-only fixture unpacking and ephemeral mock archive inspection.

## Rationale

- The zip library provides explicit compression control through zip::CompressionMethod, ensuring reproducible and compact archive generation.
- Restricting writes to the designated build output directory isolates build artifacts from source control.
- Integrating path normalization via path_slash::PathExt prevents operating-system-specific path separators from corrupting archive entry structures.

## Consequences

Positive:

- Standardizes build-time archive packaging using explicit compression methods.
- Ensures build artifacts remain confined to designated output directories.
- Guarantees portable archive entry paths across different platforms.

Negative:

- Adds build-time compilation dependency overhead on third-party compression crates.
- Restricts build scripts to packaging patterns compatible with zip format specifications.

## Alternatives

- Adopting tar or gzip archive utilities for build-time packaging (rejected)
  Rejected because: The codebase standardizes on zip for vendored distribution assets, and introducing alternative formats adds redundant compression dependencies.
  When valid: Valid when target platforms or runtime environments mandate POSIX tarball packaging.
- Committing uncompressed raw source files directly into source control instead of an archive (rejected)
  Rejected because: Uncompressed raw vendored assets inflate repository size and complicate clean output tracking during builds.
  When valid: Valid when vendored code requires continuous in-tree patch editing across multiple repository contributors.

## Risks

- Cross-platform path delimiter inconsistencies when creating archive entries across different operating systems.
  Mitigation: Enforce normalized path conversions via path_slash::PathExt prior to adding entries into zip archives.
  Owner: Engineering Team
- Build output directory leakage or collisions during concurrent compilation phases.
  Mitigation: Confine all generated archive writes to the environment-specified output directory variable.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Verify that all archive file creation operations target paths derived from the build environment output directory variable.
- Normalize all relative archive paths to POSIX slash conventions using path_slash::PathExt before writing archive directory headers.

## Continuation Context

Verify commands:

- Discover the project build execution script from the repository manifest and run the build-time asset packaging step.
- Discover and execute the automated test suite associated with vendored asset extraction and archive validation.

Accept when:

- Archive files are successfully generated in the environment output directory using the configured compression method.
- Automated verification routines confirm archive structural integrity across target platforms.

## Enforcement

- Verified by: Automated continuous integration checks executing build scripts and test suites.
- Verified by: Peer code reviews auditing changes to build-time packaging logic.
- Violation handling: Continuous integration builds fail if archive packaging outputs outside designated build output directories or encounters unhandled compression errors.
- Violation handling: Code review rejection for any build script introducing alternate unvetted archive libraries.
- Exception process: Submit an architectural review request with justification if an alternative packaging format is strictly required by target runtimes.
