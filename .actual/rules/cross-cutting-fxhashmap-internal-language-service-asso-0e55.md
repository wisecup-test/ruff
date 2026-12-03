---
version: 2
name: cross-cutting-fxhashmap-internal-language-service-asso-0e55
description: "Adoption of rustc_hash::FxHashMap for Internal Language Service Associative Maps: Modules Handling Untrusted External Inputs Across"
metadata:
  actual:
    adr_id: 0e5507d6-70c1-48ee-bd78-523b53ed3e6f
    status: accepted
    candidate_group_id: 604a3c48-85ec-4a6a-8bda-0c62ac9ccfdb
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of rustc_hash::FxHashMap for Internal Language Service Associative Maps: Modules Handling Untrusted External Inputs Across

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal language service components, syntax tree traversals, and diagnostic caches.
- Associative mapping structures indexed by identifiers, spans, tokens, or internal symbol keys.

### Rules

- **R-0E5507D6-001** MUST_NOT: Modules handling untrusted external inputs across network boundaries MUST_NOT use rustc_hash::FxHashMap where algorithmic complexity attacks can degrade service availability.

### Verify

- bash -c 'find . -name "*.*" -exec grep -l "rustc_hash::FxHashMap" {} +'
- bash -c 'echo "Discover project build tool and execute static analysis and test validation suites"'
- bash -c 'echo "Discover project dependency manifests and verify lockfile resolution matches approved dependencies"'

**Accept when:**

- All internal symbol tables, syntax caches, and language service lookups utilize rustc_hash::FxHashMap instead of standard cryptographic hashing maps.
- Project test suites and static analysis checks pass without regressions.
- Dependency resolution artifacts verify that the adopted collection library is locked to an approved release.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and code quality verification suites executed during continuous integration.
- Verified by: Peer code reviews verifying appropriate collection choices for new associative lookup tables.
- Violation handling: Pull requests introducing unapproved generic associative maps in internal analysis routines are blocked until resolved.
- Exception process: Exceptions for network-facing boundaries or security-critical paths require review and approval from the architecture team.
- Exception process: Approved exceptions must be documented with explicit rationale explaining why cryptographic collision resistance is necessary.
</enforcement>
