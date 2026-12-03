---
version: 2
name: cross-cutting-seahasher-adoption-cache-key-hashing-976b
description: "seahash::SeaHasher Adoption for Cache Key Hashing: Public Cache Key Interfaces Encapsulate Seahash"
metadata:
  actual:
    adr_id: 976bb7de-2e90-4602-ad0d-7a1a129fc773
    status: accepted
    candidate_group_id: 9d61b143-034a-4895-8723-fab6d268b3eb
    evidence:
      source: deep
  scope:
    root: crates/ruff_cache
    paths:
      - src/**
---

# seahash::SeaHasher Adoption for Cache Key Hashing: Public Cache Key Interfaces Encapsulate Seahash

Scope: applies to `crates/ruff_cache/src/**`.

These rules are ALWAYS ACTIVE for:
- Cache key calculation and digest generation within caching components
- Non-cryptographic hashing for artifact indexing and cache entry lookup

### Rules

- **R-976BB7DE-001** MUST: Public cache key interfaces MUST encapsulate seahash::SeaHasher within the CacheKeyHasher contract, exposing construction through new rather than exposing raw hasher state.

### Verify

- Discover and run the project test runner targeting the cache key component to verify key generation determinism
- Discover and execute the project linter and static analysis verification suite to confirm abstraction compliance

**Accept when:**

- CacheKeyHasher produces deterministic CacheKey values for identical inputs across verification runs
- All test suites covering cache key generation and hashing execute successfully without regressions

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test execution and static analysis checks
- Verified by: Peer code review verifying adherence to cache key abstraction boundaries
- Violation handling: Changes introducing direct instantiations of alternative hashers or bypassing CacheKeyHasher boundaries are rejected during review
- Exception process: Engineers submit an architectural deviation proposal documenting performance requirements and collision trade-offs for review by the engineering team
</enforcement>
