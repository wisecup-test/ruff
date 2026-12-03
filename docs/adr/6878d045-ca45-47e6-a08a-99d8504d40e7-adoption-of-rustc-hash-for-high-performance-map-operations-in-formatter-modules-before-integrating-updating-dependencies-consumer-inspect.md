---
version: 2
name: 6878d045-ca45-47e6-a08a-99d8504d40e7-adoption-of-rustc-hash-for-high-performance-map-operations-in-formatter-modules-before-integrating-updating-dependencies-consumer-inspect
description: "Adoption of rustc_hash for High-Performance Map Operations in Formatter Modules: Before Integrating Updating Dependencies Consumer Inspect"
metadata:
  actual:
    adr_id: 6878d045-ca45-47e6-a08a-99d8504d40e7
    status: accepted
    candidate_group_id: e1fefeca-a982-4392-9616-f3178bfccc27
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# Adoption of rustc_hash for High-Performance Map Operations in Formatter Modules: Before Integrating Updating Dependencies Consumer Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_formatter`

Applies to:
- `src/**`

## Context

- Formatting engines process extensive syntax trees, formatting elements, and layout buffers where map operations occur on hot execution paths.
- Standard associative collections default to cryptographically secure hashing functions designed to resist collision attacks at the expense of runtime throughput.
- Static analysis of formatter subsystems reveals consistent adoption of rustc_hash fast mapping primitives across document modeling and buffer state management.

## Problem Statement

High-throughput formatting requires evaluating deeply nested document elements, tracking buffer positions, and managing layout tags without introducing lookup latency. The standard collection library defaults to cryptographically resistant hashing, which introduces measurable overhead in performance-critical compiler and formatting passes where hash-flooding attacks are not a threat vector.

## Decision

- **R-6878D045-001** MUST: Before integrating or updating dependencies, the consumer MUST inspect the repository lock artifact to discover and resolve the exact locked version of rustc_hash.

## Policy Block

In scope:

- Internal formatting engine modules managing syntax trees, format elements, layout buffers, and document serialization.

Out of scope:

- Public interfaces requiring standard collection interoperability, or subsystems processing untrusted external inputs vulnerable to collision-based denial-of-service.

Exceptions:

- **EXC-20-001** A subsystem requires standard collection interoperability or explicit resistance against hash collision attacks.
  Approval: Architecture review by the formatting core maintainers.
  Documentation: Record the security rationale and performance profiling data in the module documentation.

## Rationale

- The formatting engine repeatedly queries and inserts buffer positions and document elements where hashing throughput directly impacts overall formatting latency.
- Keys used within the formatter are generated internally from bounded source code ranges and syntax nodes rather than untrusted network payloads, making HashDoS mitigations redundant.
- Adopting rustc_hash::FxHashMap across document and buffer modules provides compiler-grade hashing performance with minimal abstraction cost.

## Consequences

Positive:

- Significantly reduces hashing overhead across high-frequency formatting, buffering, and interning operations.
- Aligns formatting data structures with compiler-grade performance standards for token and layout processing.
- Ensures consistent associative map semantics and memory efficiency across document and buffer modules.

Negative:

- Keys derived from untrusted external sources can induce worst-case quadratic lookup degradation due to lack of HashDoS protection.
- Engineers must consciously select the specialized map structure rather than relying on standard language defaults.

## Alternatives

- Standard Library Cryptographic Hashing Map (rejected)
  Rejected because: Standard library mapping collections default to cryptographically resistant hashing, incurring unacceptable latency penalties during repetitive formatting element traversals.
  When valid: When processing unvalidated external key data where algorithmic collision attacks represent a credible security risk.
- AHash Hardware Accelerated Hashing Provider (rejected)
  Rejected because: The project standardizes on rustc_hash to match compiler-grade formatting data structures with minimal dependency footprint and deterministic single-threaded throughput.
  When valid: When hardware-accelerated instructions are uniformly available across all target deployment architectures and runtime environments.

## Risks

- Non-cryptographic hashing algorithms are susceptible to worst-case quadratic degradation if keys trigger pathological collisions.
  Mitigation: Restrict fast hashing map usage to internal compiler and formatter representations where keys are compiler-generated or bounded syntax ranges.
  Owner: Engineering Team
- Inconsistent map usage across modules could degrade formatting performance or cause architectural fragmentation.
  Mitigation: Enforce uniform collection adoption through automated lint checks and code review gates across formatting crates.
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
- Ensure that map initializations in formatting buffers and document display routines import FxHashMap rather than default standard library collections.
- Verify that interned elements and buffer position trackers leverage integer keys or bounded text ranges to maximize fast hashing efficiency.

## Continuation Context

Verify commands:

- Discover and execute the project unit test suite to verify document display and formatting buffer consistency.
- Discover and run the project static analysis and linting verification scripts to ensure uniform collection usage across formatting modules.

Accept when:

- All unit tests exercising document formatting, tag validation, and buffer positions pass without regressions.
- Static verification scripts confirm zero unauthorized standard collection hashing usage in core formatting crates.

## Enforcement

- Verified by: Automated continuous integration test suites and static analysis linters.
- Verified by: Peer code review for all pull requests modifying formatter data structures and buffer operations.
- Violation handling: Pull requests introducing standard hashing maps in hot formatting paths will be blocked until converted to the approved fast map implementation.
- Exception process: Submit an architectural review request with accompanying performance profiling data and threat modeling justification to the module maintainers.
