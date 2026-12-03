---
version: 2
name: 0624fa7e-9f70-46ad-ba29-9437ddd818b2-seahash-seahasher-adoption-for-cache-key-hashing-before-incorporating-modifying-seahash-seahasher-usages
description: "seahash::SeaHasher Adoption for Cache Key Hashing: Before Incorporating Modifying Seahash Seahasher Usages"
metadata:
  actual:
    adr_id: 0624fa7e-9f70-46ad-ba29-9437ddd818b2
    status: accepted
    candidate_group_id: 9d61b143-034a-4895-8723-fab6d268b3eb
    evidence:
      source: deep
  scope:
    root: crates/ruff_cache
    paths:
      - src/**
---

# seahash::SeaHasher Adoption for Cache Key Hashing: Before Incorporating Modifying Seahash Seahasher Usages

Date: 2025-02-17
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_cache`

Applies to:
- `src/**`

## Context

- Deterministic cache key generation requires an efficient non-cryptographic hashing algorithm capable of processing varying byte sequences with low latency
- Cryptographic hash algorithms introduce unnecessary computational overhead that impairs performance during high-frequency cache resolution
- The cache subsystem encapsulates key calculation mechanics behind dedicated public contracts to insulate consumers from algorithm details

## Problem Statement

High-frequency caching operations require fast, deterministic hash calculation to identify artifacts and invalidate stale entries without incurring the computational penalty of cryptographic algorithms or exposing raw hashing mechanics across module boundaries.

## Decision

- **R-0624FA7E-001** MUST: Before incorporating or modifying seahash::SeaHasher usages, the consumer MUST inspect the repository dependency lock artifact to resolve the exact pinned version and confirm API compatibility against official documentation.

## Policy Block

In scope:

- Cache key calculation and digest generation within caching components
- Non-cryptographic hashing for artifact indexing and cache entry lookup

Out of scope:

- Security-sensitive cryptographic authentication, secret hashing, or digital signature verification
- Cross-system persistent serialization formats requiring cryptographic tamper resistance

## Rationale

- Evidence in the caching module establishes seahash::SeaHasher backing CacheKeyHasher to deliver high-throughput key generation
- Encapsulating seahash::SeaHasher within CacheKeyHasher isolates consumers from external hashing library details while providing a clean public interface via new
- Adopting a dedicated non-cryptographic hasher optimizes lookup performance while maintaining deterministic cache identification

## Consequences

Positive:

- Hashing computational overhead is minimized during cache key evaluation paths
- Public CacheKey and CacheKeyHasher interfaces isolate calling code from internal hasher implementation details
- Deterministic hashing behavior ensures consistent cache lookup and artifact invalidation keys

Negative:

- Generated hash values do not provide cryptographic collision resistance and are unsuitable for security-sensitive operations
- Cache key structures depend directly on the specific 64-bit non-cryptographic hashing characteristics of seahash::SeaHasher

## Alternatives

- Standard library default SipHash hasher (rejected)
  Rejected because: SipHash incorporates cryptographic protection against collision attacks that introduces unnecessary latency overhead in non-adversarial cache indexing
  When valid: When hashing untrusted external inputs into public hash collections subject to collision denial-of-service risks
- Cryptographic digest algorithms (rejected)
  Rejected because: Cryptographic digest algorithms require significant computational cycles that degrade high-frequency cache evaluation throughput
  When valid: When generating cryptographically secure digests or tamper-evident signatures across security boundaries

## Risks

- Accidental use of non-cryptographic cache hash values in security-sensitive boundaries
  Mitigation: Encapsulate hashing strictly within cache key contracts and restrict public visibility of raw hasher implementations
  Owner: Engineering Team
- Hash collisions across large cache spaces if input keys lack sufficient entropy
  Mitigation: Structure cache key feeds to incorporate domain-specific prefixes and disambiguating metadata before hashing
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
- Construct CacheKeyHasher via new and feed key components sequentially to assemble the final CacheKey representation
- Normalize structured input data into consistent byte sequences before writing them into the hasher state

## Continuation Context

Verify commands:

- Discover and run the project test runner targeting the cache key component to verify key generation determinism
- Discover and execute the project linter and static analysis verification suite to confirm abstraction compliance

Accept when:

- CacheKeyHasher produces deterministic CacheKey values for identical inputs across verification runs
- All test suites covering cache key generation and hashing execute successfully without regressions

## Enforcement

- Verified by: Automated continuous integration test execution and static analysis checks
- Verified by: Peer code review verifying adherence to cache key abstraction boundaries
- Violation handling: Changes introducing direct instantiations of alternative hashers or bypassing CacheKeyHasher boundaries are rejected during review
- Exception process: Engineers submit an architectural deviation proposal documenting performance requirements and collision trade-offs for review by the engineering team
