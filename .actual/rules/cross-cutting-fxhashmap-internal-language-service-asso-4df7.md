---
version: 2
name: cross-cutting-fxhashmap-internal-language-service-asso-4df7
description: "Adoption of rustc_hash::FxHashMap for Internal Language Service Associative Maps: Collections Storing Intermediate Ast Traversal State"
metadata:
  actual:
    adr_id: 4df7d083-ffca-4ce0-8ff3-12f6262fddf4
    status: accepted
    candidate_group_id: 604a3c48-85ec-4a6a-8bda-0c62ac9ccfdb
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of rustc_hash::FxHashMap for Internal Language Service Associative Maps: Collections Storing Intermediate Ast Traversal State

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal language service components, syntax tree traversals, and diagnostic caches.
- Associative mapping structures indexed by identifiers, spans, tokens, or internal symbol keys.

### Rules

- **R-4DF7D083-001** SHOULD: Collections storing intermediate AST traversal state, cursor positions, or syntax node spans SHOULD instantiate rustc_hash::FxHashMap to optimize repeated key hashing throughput.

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
