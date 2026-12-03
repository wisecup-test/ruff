---
version: 2
name: 77580603-6267-4e3a-a5ff-3b53a8f3408d-adopt-std-collections-hashmap-for-associative-mappings-and-rule-verification-state-modules-performing-membership-verification-key-lookups
description: "Adopt std::collections::HashMap for Associative Mappings and Rule Verification State: Modules Performing Membership Verification Key Lookups"
metadata:
  actual:
    adr_id: 77580603-6267-4e3a-a5ff-3b53a8f3408d
    status: accepted
    candidate_group_id: 1424dad2-e5f3-4f61-ae8b-0c44dcf58021
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adopt std::collections::HashMap for Associative Mappings and Rule Verification State: Modules Performing Membership Verification Key Lookups

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Static analysis rules and validation routines require efficient in-memory associative storage to track symbol occurrences, loop mutations, and rule redirection targets.
- Consistent data structures across rule implementations reduce cognitive overhead and simplify state management during abstract syntax tree inspection.
- The codebase requires standard key-value map semantics that ensure deterministic lookup behavior without introducing unnecessary external module dependencies.

## Problem Statement

Rule evaluation and linting checks frequently require tracking mutable references, checking identifier collisions, and validating alias redirections across abstract syntax tree nodes. Without an established architectural standard for in-memory associative lookups, disparate modules risk adopting incompatible map implementations or inefficient sequential searches, complicating maintenance and review.

## Decision

- **R-77580603-001** MUST: Modules performing membership verification or key lookups MUST query std::collections::HashMap using direct key references rather than iterating sequentially through collection entries.

## Policy Block

In scope:

- Static analysis rule inspection functions requiring in-memory identifier or symbol lookup tables
- Rule alias and redirect verification routines that validate code mappings against active rulesets
- Semantic checks requiring mutable state accumulation during AST traversal

Out of scope:

- Ordered sequences or continuous buffers where contiguous array structures provide optimal cache locality
- Read-only sets of fixed scalar values where compact bitflags or enum arrays are sufficient

## Rationale

- Adopting std::collections::HashMap provides predictable amortized constant-time lookups for identifier tracking and alias redirection validation across linter modules.
- Standardizing on std::collections::HashMap minimizes friction across distinct rule implementations by relying on well-understood standard interfaces without auxiliary dependency weight.
- The standard map implementation integrates cleanly with lazy initialization primitives for thread-safe global lookup tables.

## Consequences

Positive:

- Uniform key-value mapping interfaces across all rule checking and redirect validation modules.
- Zero additional external runtime dependency overhead for core associative data structure operations.
- Thread-safe read access when combined with standard lazy initialization primitives across concurrent analysis passes.

Negative:

- Standard hashing implementations introduce slight hashing overhead compared to specialized non-cryptographic hashers in tight analysis loops.
- Dynamic heap allocation per map instance may increase memory fragmentation when processing large numbers of small AST scopes.

## Alternatives

- Sequential linear scans across slice or vector collections for identifier lookups (rejected)
  Rejected because: Linear searches scale with quadratic complexity when checking nested identifiers and multiple rule redirects against large scopes.
  When valid: Collections guaranteed to contain fewer than five elements where heap allocation overhead outweighs search costs.
- Ordered tree map structures for key-value associations (rejected)
  Rejected because: Logarithmic lookup time and tree node allocation overhead add unnecessary latency when sorted traversal of keys is not required.
  When valid: Scenarios requiring deterministic in-order iteration over keys during diagnostic reporting.

## Risks

- Excessive memory allocation overhead if maps are instantiated repeatedly within deeply nested visitor callbacks.
  Mitigation: Encapsulate map instances at the rule boundary and reuse allocated capacity across AST traversal iterations where feasible.
  Owner: engineering team
- Performance bottlenecks from default hasher overhead in high-throughput linting pipelines.
  Mitigation: Profile rule execution times in continuous integration pipelines and consider custom hasher state only if profiling demonstrates measurable hash bottlenecks.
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
- Pre-allocate map capacity when the number of keys or visited identifiers is known in advance to avoid repetitive rehashing and heap reallocations.
- For globally shared lookup tables, combine std::collections::HashMap with thread-safe synchronization containers to guarantee initialization safety across worker threads.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the unit and integration test suite to verify rule redirect lookups and rule evaluation assertions.
- Discover and run the project linting and static analysis verification suite to ensure compliant data structure usage across inspection rules.

Accept when:

- All unit tests exercising rule redirect tables and AST identifier lookups pass without panics or assertion failures.
- Static analysis and test verification workflows complete with zero errors.

## Enforcement

- Verified by: Automated test suites executed during continuous integration workflows.
- Verified by: Peer code review evaluating associative collection choices and state encapsulation in rule definitions.
- Violation handling: Pull requests introducing unencapsulated linear searches or uncoordinated lookup mechanisms will be flagged during review for remediation.
- Violation handling: Test failures caused by conflicting redirect lookups or unhandled map lookups will block merge validation.
- Exception process: Performance-critical rule hot spots requiring specialized low-overhead data structures must document benchmark measurements and obtain approval from the architectural review team.
