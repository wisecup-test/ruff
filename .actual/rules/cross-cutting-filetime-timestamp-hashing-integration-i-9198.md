---
version: 2
name: cross-cutting-filetime-timestamp-hashing-integration-i-9198
description: "filetime::FileTime Timestamp Hashing Integration: Implementations Normalize Timestamp Precision Across Operating"
metadata:
  actual:
    adr_id: 91981128-17b0-458a-b97f-95835ec1d78f
    status: accepted
    candidate_group_id: 477f00cf-83d6-41df-ae2c-0f9f1417a713
    evidence:
      source: deep
  scope:
    root: crates/ruff_cache
    paths:
      - src/**
---

# filetime::FileTime Timestamp Hashing Integration: Implementations Normalize Timestamp Precision Across Operating

Scope: applies to `crates/ruff_cache/src/**`.

These rules are ALWAYS ACTIVE for:
- Cache key computation routines and file freshness validation logic.
- Modules requiring hashing of filesystem modification timestamps.

### Rules

- **R-91981128-001** SHOULD: Implementations SHOULD normalize timestamp precision across operating systems when evaluating filetime::FileTime equality and hashing.

### Verify

- Discover and run the test suite for the caching module to verify timestamp hash stability.
- Run repository verification checks to ensure compliance with hashing contracts across targets.

**Accept when:**

- All unit and integration tests covering timestamp hashing pass successfully.
- Cache key generation deterministically produces identical hashes for identical filetime::FileTime values.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test execution.
- Verified by: Peer review of modifications to cache key calculation and timestamp adaptation.
- Violation handling: Code reviews reject any direct hashing of unadapted timestamp types.
- Violation handling: Continuous integration failures on timestamp hashing discrepancies block pull request merging.
- Exception process: Exceptions require approval from the architecture review group with justification for alternative timestamp handling.
</enforcement>
