---
version: 2
name: 0d9a5bb9-20bd-4957-b881-4c59fc020890-filetime-filetime-timestamp-hashing-integration-consumers-discover-repository-dependency-manifest-inspect
description: "filetime::FileTime Timestamp Hashing Integration: Consumers Discover Repository Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 0d9a5bb9-20bd-4957-b881-4c59fc020890
    status: accepted
    candidate_group_id: 477f00cf-83d6-41df-ae2c-0f9f1417a713
    evidence:
      source: deep
  scope:
    root: crates/ruff_cache
    paths:
      - src/**
---

# filetime::FileTime Timestamp Hashing Integration: Consumers Discover Repository Dependency Manifest Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_cache`

Applies to:
- `src/**`

## Context

- File modification timestamps are tracked to determine whether cached analysis artifacts remain valid.
- The external type filetime::FileTime provides cross-platform file timestamp inspection but does not provide a standard hashing implementation out of the box.
- Cache key generation requires types to implement std::hash::Hash to contribute to composite cache identity computation.

## Problem Statement

Cache validation relies on inspecting file modification timestamps to invalidate stale entries. However, the external filetime::FileTime type lacks an intrinsic std::hash::Hash implementation, preventing direct inclusion into cache key hashing pipelines without an explicit adaptation layer.

## Decision

- **R-0D9A5BB9-001** MUST: Consumers MUST discover the repository dependency manifest and inspect the authoritative lock artifact to resolve the exact locked version of the external timestamp library before implementation.

## Policy Block

In scope:

- Cache key computation routines and file freshness validation logic.
- Modules requiring hashing of filesystem modification timestamps.

Out of scope:

- In-memory caching mechanisms that do not track filesystem state.
- Direct filesystem access routines outside the caching subsystem.

## Rationale

- Adapting filetime::FileTime with std::hash::Hash encapsulates platform-specific timestamp discrepancies behind a unified hashing contract.
- Restricting timestamp hashing to a dedicated adapter prevents disparate components from implementing divergent timestamp serialization strategies.
- Evidence indicates localized usage within caching logic to bridge third-party timestamp structures with standard hashing interfaces.

## Consequences

Positive:

- Provides deterministic hash generation for cached artifacts based on file modification times.
- Isolates external timestamp handling from downstream cache consumers.
- Enables uniform cache key generation across distinct platform file time representations.

Negative:

- Introduces an external dependency adapter that must be maintained as upstream types evolve.
- Requires careful handling of platform timestamp resolution differences during hashing.

## Alternatives

- Rely exclusively on standard library filesystem metadata timestamps (rejected)
  Rejected because: Standard library filesystem time representations exhibit platform-dependent precision and portability variations across supported platforms.
  When valid: Valid when application execution is strictly limited to platforms with identical standard library timestamp fidelity.
- Hash file contents directly instead of modification timestamps (rejected)
  Rejected because: Reading and hashing complete file contents incurs substantial input-output overhead compared to checking filetime::FileTime metadata.
  When valid: Valid when absolute content integrity is mandatory and input-output overhead is negligible.

## Risks

- Upstream changes in external timestamp representation could alter hash values and invalidate existing cache entries.
  Mitigation: Pin dependency versions in the lock artifact and include integration tests verifying timestamp hash stability.
  Owner: engineering team
- Coarse filesystem timestamp resolution on certain filesystems could produce hash collisions for rapid consecutive modifications.
  Mitigation: Incorporate file size and auxiliary attributes into composite cache keys alongside filetime::FileTime.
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
- Derive the newtype or wrapper structure in the cache module implementing std::hash::Hash for filetime::FileTime.
- Ensure timestamp hashing accounts for seconds and nanoseconds uniformly across platforms.

## Continuation Context

Verify commands:

- Discover and run the test suite for the caching module to verify timestamp hash stability.
- Run repository verification checks to ensure compliance with hashing contracts across targets.

Accept when:

- All unit and integration tests covering timestamp hashing pass successfully.
- Cache key generation deterministically produces identical hashes for identical filetime::FileTime values.

## Enforcement

- Verified by: Automated continuous integration test execution.
- Verified by: Peer review of modifications to cache key calculation and timestamp adaptation.
- Violation handling: Code reviews reject any direct hashing of unadapted timestamp types.
- Violation handling: Continuous integration failures on timestamp hashing discrepancies block pull request merging.
- Exception process: Exceptions require approval from the architecture review group with justification for alternative timestamp handling.
