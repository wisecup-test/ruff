---
version: 2
name: 504c0f46-360c-4824-bbe9-7497078f7f2e-ruff-db-vendored-vendoredfilesystem-in-memory-state-consistency-verification-systems-that-provide-vendored-virtual-file
description: "ruff_db::vendored::VendoredFileSystem In-Memory State Consistency Verification: Systems That Provide Vendored Virtual File"
metadata:
  actual:
    adr_id: 504c0f46-360c-4824-bbe9-7497078f7f2e
    status: accepted
    candidate_group_id: 00ff54f7-24e9-4aa8-a344-267891efc3cb
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - src/**
---

# ruff_db::vendored::VendoredFileSystem In-Memory State Consistency Verification: Systems That Provide Vendored Virtual File

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `src/**`

## Context

- Virtual file systems decouple runtime path queries and module resolution from physical disk access by exposing in-memory representations of bundled resources.
- Discrepancies between underlying vendored disk hierarchies and virtual filesystem indexing structures can introduce runtime resolution failures that bypass static compilation checks.
- Build-time byte array embedding requires affirmative verification that bundled archive contents remain intact, accessible, and correctly structured.

## Problem Statement

In-memory virtual file system abstractions representing vendored assets risk silent divergence from underlying vendor stubs, potentially leading to missing symbols or invalid path resolution at runtime if build-time byte arrays or filesystem mappings become corrupted or desynchronized.

## Decision

- **R-504C0F46-001** MUST: Systems that provide vendored virtual file system projections using ruff_db::vendored::VendoredFileSystem MUST maintain exhaustive unit test suites that verify structural parity between physical asset sources and in-memory virtual representations.

## Policy Block

In scope:

- Test suites governing modules that wrap, embed, or expose ruff_db::vendored::VendoredFileSystem.
- Modules responsible for packaging and compiling vendored stubs into in-memory data structures.

Out of scope:

- General business logic components consuming virtual file systems through established high-level interfaces.
- Dynamic file system operations performed against host operating system temporary directories outside vendored abstractions.

## Rationale

- Physical traversal of vendor directories cross-referenced with ruff_db::vendored::VendoredFileSystem queries ensures complete synchronization between source stubs and virtual representations.
- Validating entry metadata kinds guarantees that directory-file hierarchy semantics remain identical across virtual and physical boundaries.
- Inspecting decompressed byte stream slices validates build artifact integrity without requiring runtime extraction to disk.

## Consequences

Positive:

- Eliminates silent runtime path resolution errors caused by missing or corrupted vendored assets.
- Provides immediate regression detection when vendor directory contents or structural layouts are modified.
- Guarantees data integrity for embedded byte buffers representing virtual stubs before distribution.

Negative:

- Couples test execution to physical vendor directory presence and layout stability.
- Increases test suite duration due to recursive traversal of vendor stub hierarchies.

## Alternatives

- Rely exclusively on end-to-end integration tests using vendored stubs (rejected)
  Rejected because: Integration tests fail to detect missing individual stubs that are not explicitly exercised by existing integration scenarios.
  When valid: Small monolithic applications where complete end-to-end coverage touches every vendored file.
- Dynamic filesystem extraction on demand at runtime (rejected)
  Rejected because: Introduces disk I/O overhead and permissions volatility compared to pure in-memory virtual filesystem queries.
  When valid: Environments where executable binaries cannot accommodate embedded byte payloads.

## Risks

- Source vendor directories becoming empty or missing during checkout, producing a vacuous passing test
  Mitigation: Enforce explicit assertions that the directory traversal produces at least one entry
  Owner: engineering team
- Path encoding discrepancies causing false negatives during UTF-8 conversion to virtual paths
  Mitigation: Standardize on strict conversion methods that panic with descriptive diagnostics upon invalid encoding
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
- Construct unit tests within the same module boundary as the virtual file system implementation to access internal byte symbols directly.
- Ensure path sanitization and prefix stripping are performed before attempting conversion to virtual path representations.

## Continuation Context

Verify commands:

- Discover the workspace test execution script or configuration from the repository manifest and execute the unit test suite targeting vendored file system modules.
- Discover and run the project static verification and linting commands to ensure test modules meet codebase hygiene guidelines.

Accept when:

- All unit tests exercising virtual file system consistency and byte payload integrity pass without panics or assertion errors.
- The vendored file system test suite validates complete coverage over all on-disk vendor entries without skipped iterations.

## Enforcement

- Verified by: Automated continuous integration pipeline running test suites on every pull request.
- Verified by: Mandatory peer code review for changes affecting vendored directories or virtual file system definitions.
- Violation handling: Pull request checks fail automatically if virtual file system consistency tests fail.
- Violation handling: Inconsistent or desynchronized stubs must be re-vendored and re-tested before merge approval.
- Exception process: Any intentional deviation or stub omission requires documented justification and explicit approval from the core architecture team.
