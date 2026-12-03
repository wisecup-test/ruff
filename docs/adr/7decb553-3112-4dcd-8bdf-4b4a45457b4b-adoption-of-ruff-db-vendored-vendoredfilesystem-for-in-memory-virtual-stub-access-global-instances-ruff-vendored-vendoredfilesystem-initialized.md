---
version: 2
name: 7decb553-3112-4dcd-8bdf-4b4a45457b4b-adoption-of-ruff-db-vendored-vendoredfilesystem-for-in-memory-virtual-stub-access-global-instances-ruff-vendored-vendoredfilesystem-initialized
description: "Adoption of ruff_db::vendored::VendoredFileSystem for In-Memory Virtual Stub Access: Global Instances Ruff Vendored Vendoredfilesystem Initialized"
metadata:
  actual:
    adr_id: 7decb553-3112-4dcd-8bdf-4b4a45457b4b
    status: accepted
    candidate_group_id: 775a45ec-8f8a-4440-b5bb-649348bd4c6f
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - src/**
---

# Adoption of ruff_db::vendored::VendoredFileSystem for In-Memory Virtual Stub Access: Global Instances Ruff Vendored Vendoredfilesystem Initialized

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_vendored`

Applies to:
- `src/**`

## Context

- Type checking and static analysis components require access to standard library and vendored stubs without binding runtime evaluation to host disk file layouts.
- Vendored archive stubs are embedded directly into binary artifacts to maintain standalone execution capabilities.
- A virtual file system abstraction coordinates file lookup, existence checks, and metadata retrieval across embedded assets.

## Problem Statement

Relying on direct host filesystem operations to inspect vendored standard library stubs introduces external I/O latency, platform-specific path separator mismatches, and deployment coupling, necessitating an in-memory virtual file system representation with strict path validation.

## Decision

- **R-7DECB553-001** SHOULD: Global instances of ruff_db::vendored::VendoredFileSystem SHOULD be initialized lazily using thread-safe synchronization primitives like std::sync::LazyLock to avoid repeated initialization overhead.

## Policy Block

In scope:

- Workspace crates and modules providing or querying in-memory vendored type stubs.
- Virtual file system access routines operating on embedded archive data.

Out of scope:

- Physical user source file operations handled by external host file system drivers.
- Non-vendored external library stubs resolved dynamically at runtime.

## Rationale

- Using ruff_db::vendored::VendoredFileSystem unifies path querying and file metadata inspection under a consistent virtual interface.
- Enforcing ruff_db::vendored::VendoredPath prevents malformed UTF-8 and invalid relative path traversals within embedded archives.
- Initializing the virtual file system via thread-safe lazy evaluation eliminates repetitive decompression across concurrent analysis passes.

## Consequences

Positive:

- Eliminates external disk I/O latency when resolving static type stubs.
- Provides cross-platform path consistency and UTF-8 validation through VendoredPath.
- Ensures self-contained binary distribution without host filesystem stub dependencies.

Negative:

- Increases binary footprint due to embedded vendored archive byte arrays.
- Requires in-memory virtual file system data structures that consume working set memory.

## Alternatives

- Extract vendored stubs to temporary directories on the host filesystem at runtime (rejected)
  Rejected because: Introduces disk I/O overhead, temporary directory management failures, and platform-specific path serialization issues
  When valid: When operating in memory-constrained environments where binary size is strictly bounded
- Direct unindexed archive traversal on every stub request (rejected)
  Rejected because: Results in repeated archive decompression and linear search costs across stub lookups
  When valid: When stub accesses are rare single-file queries

## Risks

- Inconsistency between vendored archive contents and virtual file system indexing
  Mitigation: Automated test suites verify entry parity and directory kind matching between archive contents and the virtual file system
  Owner: engineering team
- Memory consumption from uncompressed archive data structures
  Mitigation: Use lazy initialization to defer virtual file system materialization until requested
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
- Ensure virtual file system instances are cached using lazy synchronization abstractions to avoid redundant allocations across threads.
- Validate all path inputs using the vendored path abstraction before performing existence or metadata checks.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution script from the repository manifest and run the unit test suite verifying virtual file system integrity.
- Discover and run the project linter and static verification harness to validate vendored path type constraints across all modules.

Accept when:

- The virtual file system test suite executes and confirms all vendored entries match expected metadata and path structures without errors.
- Verification checks confirm all paths queried against the virtual file system are typed as VendoredPath instances.

## Enforcement

- Verified by: Automated test suites verifying virtual file system consistency against embedded archives.
- Verified by: Static analysis and architectural review of module import boundaries.
- Violation handling: Pull request build failures when unit tests detecting file system stub mismatches fail.
- Violation handling: Code review rejection for direct host path lookups targeting vendored resources.
- Exception process: Submit an architectural exception request documented with memory and performance profiling rationale to the project maintainers.
