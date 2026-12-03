---
version: 2
name: 63418493-5f20-4204-a4a8-fe68a810094f-adoption-of-rustc-hash-fxhashmap-for-internal-language-service-associative-maps-before-writing-code-that-utilizes-versioned
description: "Adoption of rustc_hash::FxHashMap for Internal Language Service Associative Maps: Before Writing Code That Utilizes Versioned"
metadata:
  actual:
    adr_id: 63418493-5f20-4204-a4a8-fe68a810094f
    status: accepted
    candidate_group_id: 604a3c48-85ec-4a6a-8bda-0c62ac9ccfdb
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of rustc_hash::FxHashMap for Internal Language Service Associative Maps: Before Writing Code That Utilizes Versioned

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language service features frequently construct and query in-memory lookup tables for symbol tables, syntax nodes, and import mappings.
- Standard associative map implementations employ cryptographic hashing algorithms that prioritize collision resistance over raw throughput.
- Compiler analysis workloads process high volumes of trusted source code where hashing throughput dominates query performance.

## Problem Statement

Standard library associative maps rely on cryptographic hashing algorithms designed to prevent collision attacks, which introduces measurable CPU overhead during high-frequency syntax tree queries, scope resolution, and language server responsiveness.

## Decision

- **R-63418493-001** MUST: Before writing code that utilizes versioned collection libraries, the consumer MUST inspect the project lock and resolution artifacts to confirm the exact resolved version and verify available APIs against official version documentation.

## Policy Block

In scope:

- Internal language service components, syntax tree traversals, and diagnostic caches.
- Associative mapping structures indexed by identifiers, spans, tokens, or internal symbol keys.

Out of scope:

- External public network endpoints accepting unbounded external input.
- Data structures requiring sorted key iteration where tree maps are necessary.

Exceptions:

- **EXC-20-001** Processing untrusted external input where hash-collision denial-of-service is a threat
  Approval: Security team and architecture review
  Documentation: Inline code comments explaining the security boundary and justification for cryptographic hashing

## Rationale

- Internal compiler and language server data structures operate exclusively on trusted source code where hash flooding attacks are inapplicable.
- The FxHash algorithm provides superior execution speed for small integer and pointer keys common in compiler representations.
- Adopting a consistent high-performance map collection across all IDE features prevents performance regressions and standardizes internal APIs.

## Consequences

Positive:

- Substantially reduced CPU overhead and lookup latency during syntax tree traversals and symbol indexing.
- Unified in-memory mapping conventions across all language service features.
- Minimal memory overhead for small scalar, token, and node identifier keys.

Negative:

- Vulnerability to algorithmic complexity attacks if exposed to untrusted adversarial input.
- Non-deterministic key iteration order across distinct executions and targets.

## Alternatives

- Standard library HashMap backed by default SipHash algorithm (rejected)
  Rejected because: Carries cryptographic security overhead that introduces measurable latency during repetitive AST indexing and symbol resolution.
  When valid: When handling untrusted data directly from external network boundaries where hash flooding presents a denial-of-service risk.
- Standard library BTreeMap based on balanced binary search trees (rejected)
  Rejected because: Exhibits logarithmic lookup time overhead compared to constant-time hashing for non-ordered associative mappings.
  When valid: When sorted key traversal or range-based queries are mandatory.
- Hardware-accelerated AES-based hash map collections (rejected)
  Rejected because: Introduces unnecessary binary complexity for small scalar keys where FxHash achieves superior speed in compiler and language tooling contexts.
  When valid: When medium-to-large key sizes require collision resistance alongside hardware acceleration.

## Risks

- Algorithmic collision vulnerability if untrusted external inputs are processed by non-cryptographic hashes.
  Mitigation: Restrict rustc_hash::FxHashMap strictly to internal compiler and language service operations on local source code.
  Owner: engineering team
- Non-deterministic iteration order causing erratic snapshot test diffs or divergent diagnostics.
  Mitigation: Explicitly sort keys or values prior to emitting user-facing diagnostics or test snapshots.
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
- Instantiate rustc_hash::FxHashMap directly for internal caching, AST reference tracking, and scope resolution structures.
- When deterministic output serialization is required for diagnostics or snapshot tests, sort collection entries explicitly prior to formatting.

## Continuation Context

Verify commands:

- bash -c 'find . -name "*.*" -exec grep -l "rustc_hash::FxHashMap" {} +'
- bash -c 'echo "Discover project build tool and execute static analysis and test validation suites"'
- bash -c 'echo "Discover project dependency manifests and verify lockfile resolution matches approved dependencies"'

Accept when:

- All internal symbol tables, syntax caches, and language service lookups utilize rustc_hash::FxHashMap instead of standard cryptographic hashing maps.
- Project test suites and static analysis checks pass without regressions.
- Dependency resolution artifacts verify that the adopted collection library is locked to an approved release.

## Enforcement

- Verified by: Automated static analysis and code quality verification suites executed during continuous integration.
- Verified by: Peer code reviews verifying appropriate collection choices for new associative lookup tables.
- Violation handling: Pull requests introducing unapproved generic associative maps in internal analysis routines are blocked until resolved.
- Exception process: Exceptions for network-facing boundaries or security-critical paths require review and approval from the architecture team.
- Exception process: Approved exceptions must be documented with explicit rationale explaining why cryptographic collision resistance is necessary.
