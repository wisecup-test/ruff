---
version: 2
name: 60297f3f-7fe3-46dd-a8d0-5cc2c2fa2470-adopt-regex-regex-for-ide-text-analysis-and-symbol-matching-before-implementing-modifying-code-that-references
description: "Adopt regex::Regex for IDE Text Analysis and Symbol Matching: Before Implementing Modifying Code That References"
metadata:
  actual:
    adr_id: 60297f3f-7fe3-46dd-a8d0-5cc2c2fa2470
    status: accepted
    candidate_group_id: 4af2c1c1-0c95-4d4b-8349-ca23b6b91565
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adopt regex::Regex for IDE Text Analysis and Symbol Matching: Before Implementing Modifying Code That References

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_ide`

Applies to:
- `src/**`

## Context

- Language server components require efficient and predictable lexical pattern matching for docstring formatting, markup conversion, and symbol search filtering.
- Manual character iteration across heterogeneous docstring formats and fuzzy symbol filters increases parsing fragility and maintenance burden.
- Repeated compilation of identical regular expressions during interactive queries introduces avoidable latency in language server operations.

## Problem Statement

Language server features requiring text normalization, docstring directive extraction, and symbol matching risk performance degradation and brittle parsing logic if regular expressions are recompiled at runtime or implemented using divergent ad-hoc parsing algorithms.

## Decision

- **R-60297F3F-001** MUST: Before implementing or modifying code that references external dependencies, developers MUST inspect the repository lock artifact to verify the exact resolved version and adhere to its published API contract.

## Policy Block

In scope:

- Lexical pattern matching, markup block detection, and docstring formatting within language service modules.
- Symbol name query filtering and matching algorithms in IDE navigation features.

Out of scope:

- Full syntax tree construction and semantic language parsing handled by dedicated parser databases.
- Exact substring equality and single-character delimiter operations where primitive string operations suffice.

Exceptions:

- **EXC-20-001** Dynamic query patterns generated directly from real-time user input where static compilation is impossible.
  Approval: Language service module maintainer approval
  Documentation: Document the runtime complexity bounds and input length limits preventing catastrophic backtracking.

## Rationale

- Uniform adoption of regex::Regex ensures deterministic pattern matching semantics and predictable behavior across distinct IDE analysis components.
- Pairing regex::Regex with static lazy initialization prevents runtime recompilation overhead during high-frequency language service queries.
- Encapsulating regex usage behind public domain contracts preserves module boundaries and avoids leaking lexical parser details into consumers.

## Consequences

Positive:

- Standardizes regular expression syntax handling and parsing behavior across documentation processing and symbol filtering subsystems.
- Eliminates repeated compilation latency during interactive language server requests through structured lazy initialization.
- Simplifies maintenance of multi-style docstring extraction rules and symbol matching heuristics through proven pattern matching abstractions.

Negative:

- Introduces continuous memory residency for precompiled regular expression state machines throughout the application lifecycle.
- Requires strict development discipline to prevent accidental pattern recompilation inside high-frequency analysis loops.

## Alternatives

- Hand-written character scanners and bespoke state machines for all text processing (rejected)
  Rejected because: Significantly increases parsing complexity, maintenance overhead, and bug frequency when handling multi-style docstring structures and complex symbol queries.
  When valid: Single-character delimiter splitting or trivial prefix checks where regular expression overhead is unnecessary.
- Dynamic runtime regular expression compilation inside request handling loops (rejected)
  Rejected because: Causes severe latency degradation in interactive language server workflows due to redundant parser construction and pattern compilation.
  When valid: Dynamically constructed user search queries whose pattern syntax cannot be predetermined prior to runtime invocation.

## Risks

- Accidental recompilation of regular expressions inside high-frequency query paths causing latency spikes.
  Mitigation: Require static lazy initialization for all fixed regular expressions and enforce through peer review.
  Owner: Engineering Team
- Unbounded regex execution time when scanning malformed or adversarial documentation strings.
  Mitigation: Design regular expressions to avoid catastrophic backtracking and enforce length limits on untrusted input strings.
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
- Wrap all static regular expressions in thread-safe lazy initialization wrappers to ensure single-compilation semantics across thread boundaries.
- Encapsulate regular expression matching within module-internal helpers to isolate pattern definitions from public language service contracts.

## Continuation Context

Verify commands:

- Discover the test execution configuration from the project repository and execute the unit and snapshot test suites covering language services.
- Inspect the repository dependency resolution artifact to confirm the exact resolved version of the regular expression library aligns with declared specifications.

Accept when:

- All unit and snapshot test suites covering docstring rendering and symbol querying pass without regressions.
- All static regular expressions in language service routines are initialized via thread-safe lazy containers without per-invocation recompilation.
- The dependency resolution artifact confirms the exact resolved version of the regular expression library matches the project lock definition.

## Enforcement

- Verified by: Continuous integration verification pipelines running the test suite for language service modules.
- Verified by: Peer code review ensuring pattern matching routines encapsulate regular expressions and use static lazy initialization.
- Violation handling: Pull requests introducing runtime recompilation of static patterns or unauthorized parsing dependencies will be rejected during automated checks and code review.
- Exception process: Submit an architectural proposal detailing why precompiled static regular expressions or standard matching facilities cannot fulfill the specific dynamic text processing requirement.
- Exception process: Obtain sign-off from language service module maintainers before introducing alternative pattern engines or non-static regex instantiations.
