---
version: 2
name: cross-cutting-seahasher-adoption-cache-key-hashing-9cb8
description: "seahash::SeaHasher Adoption for Cache Key Hashing: Callers Not Use Seahash Seahasher Security"
metadata:
  actual:
    adr_id: 9cb88f1f-f4be-40b2-b840-f40db840fd3f
    status: accepted
    candidate_group_id: 9d61b143-034a-4895-8723-fab6d268b3eb
    evidence:
      source: deep
  scope:
    root: crates/ruff_cache
    paths:
      - src/**
---

# seahash::SeaHasher Adoption for Cache Key Hashing: Callers Not Use Seahash Seahasher Security

Scope: applies to `crates/ruff_cache/src/**`.

These rules are ALWAYS ACTIVE for:
- Cache key calculation and digest generation within caching components
- Non-cryptographic hashing for artifact indexing and cache entry lookup

### Rules

- **R-9CB88F1F-001** MUST_NOT: Callers MUST_NOT use seahash::SeaHasher for security-sensitive cryptographic authentication, cryptographic signing, or secret-dependent hashing.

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
