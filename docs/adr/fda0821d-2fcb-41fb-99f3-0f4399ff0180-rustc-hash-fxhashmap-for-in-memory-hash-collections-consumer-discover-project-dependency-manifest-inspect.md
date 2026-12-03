---
version: 2
name: fda0821d-2fcb-41fb-99f3-0f4399ff0180-rustc-hash-fxhashmap-for-in-memory-hash-collections-consumer-discover-project-dependency-manifest-inspect
description: "rustc_hash FxHashMap for In-Memory Hash Collections: Consumer Discover Project Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: fda0821d-2fcb-41fb-99f3-0f4399ff0180
    status: accepted
    candidate_group_id: 8d80355b-c341-4f05-be89-8d8ba14c284d
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/document/**
      - src/session/**
---

# rustc_hash FxHashMap for In-Memory Hash Collections: Consumer Discover Project Dependency Manifest Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/document/**`
- `src/session/**`

## Context

- Server components require high-frequency key-value lookups across document indices, request queues, and session tracking states.
- The standard library default hashing algorithm incurs cryptographic hashing overhead that degrades performance on trusted internal server keys.
- Adoption of rustc_hash::FxHashMap across core session and document modules standardizes high-performance non-cryptographic hashing.

## Problem Statement

Standard library associative map collections utilize cryptographically resilient hashing algorithms that add unnecessary CPU latency to high-frequency in-memory indexing, session state management, and request queuing operations within the language server.

## Decision

- **R-FDA0821D-001** MUST: The consumer MUST discover the project dependency manifest and inspect the authoritative lock artifact to resolve the exact locked version of the adopted hashing library prior to implementation.

## Policy Block

In scope:

- In-memory associative map collections used within server session management, document tracking, and request handling modules.
- Internal indexing structures where keys consist of document identifiers, request identifiers, or integer indices.

Out of scope:

- Collections directly exposed to untrusted external input keys requiring algorithmic complexity attack defenses.
- Ordered collections requiring range queries or sorted key iteration.

Exceptions:

- **EXC-20-001** The collection directly ingests raw untrusted user input as keys that could be weaponized for hash collision denial-of-service attacks.
  Approval: Architecture review board and module maintainer approval
  Documentation: Inline security comment explaining why cryptographic hashing is required in the specific collection

## Rationale

- Evidence across session indexing, request handling, and document state components demonstrates repeated selection of rustc_hash::FxHashMap for internal associative storage.
- The hashing characteristics of rustc_hash provide superior execution speed for word-sized, integer, and identifier keys prevalent in language server internals.
- Restricting usage to internal server data structures mitigates algorithmic complexity collision attacks while maximizing throughput.

## Consequences

Positive:

- Significantly improved throughput and reduced CPU cycle overhead for lookups on internal document, session, and request identifier keys.
- Consistent collection interface semantics matching standard hash map paradigms across server subsystems.
- Reduced memory and compute footprint in high-frequency language server indexing loops.

Negative:

- Increased vulnerability to worst-case hash collision denial-of-service if untrusted external entities control hash keys.
- Additional third-party library dependency to maintain and track across the codebase.

## Alternatives

- Standard library default hash map with SipHash-based default hasher (rejected)
  Rejected because: Introduces measurable hashing overhead on high-frequency internal integer and pointer key lookups within compiler and language server data structures.
  When valid: When key data is sourced directly from untrusted network clients and algorithmic complexity attack mitigation is necessary.
- B-Tree map collections (rejected)
  Rejected because: Logarithmic lookup time complexity and higher branch misprediction overhead compared to constant-time hash table lookups for non-ordered key lookups.
  When valid: When keys must remain sorted or range queries over keys are required.

## Risks

- Algorithmic complexity attack risk if untrusted external clients craft colliding keys in exposed collections.
  Mitigation: Audit map key sources to ensure untrusted external data is not used directly as unhashed keys without length or collision limits.
  Owner: engineering team
- Dependency drift or API variation across library updates.
  Mitigation: Enforce version locking and manifest checks according to project dependency policies.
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
- Import rustc_hash::FxHashMap directly for associative collection declarations in internal server state and indexing modules.
- Verify that keys utilized within rustc_hash::FxHashMap are internally derived or structurally validated identifiers rather than raw untrusted network payloads.

## Continuation Context

Verify commands:

- Discover and execute the project build verification script to ensure all modules compile with the designated collection types.
- Discover and execute the project test runner to validate that collection lookups, session indexing, and document handling pass test suites.

Accept when:

- All in-memory associative lookups in server session, document, and request processing components compile with rustc_hash::FxHashMap.
- The project automated verification test suite passes without collection type regressions.

## Enforcement

- Verified by: Automated continuous integration build checks verifying type consistency across server modules.
- Verified by: Peer code reviews examining collection choices in new session and document components.
- Violation handling: Code review rejection for unapproved map collection implementations in internal server state modules.
- Violation handling: Automated build failures blocking merging when unapproved hash collections are introduced.
- Exception process: Submit an architecture review request detailing the external exposure threat model and rationale for requiring cryptographic hashing.
- Exception process: Document the exception in module documentation and track the deviation in architectural records.
