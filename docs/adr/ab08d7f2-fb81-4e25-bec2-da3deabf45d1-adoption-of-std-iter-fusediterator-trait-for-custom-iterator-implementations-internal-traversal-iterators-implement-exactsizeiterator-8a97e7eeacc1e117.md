---
version: 2
name: ab08d7f2-fb81-4e25-bec2-da3deabf45d1-adoption-of-std-iter-fusediterator-trait-for-custom-iterator-implementations-internal-traversal-iterators-implement-exactsizeiterator-8a97e7eeacc1e117
description: "Adoption of std::iter::FusedIterator Trait for Custom Iterator Implementations: Internal Traversal Iterators Implement Exactsizeiterator Doubleendediterator"
metadata:
  actual:
    adr_id: ab08d7f2-fb81-4e25-bec2-da3deabf45d1
    status: accepted
    candidate_group_id: de230819-187d-43a0-b4e3-6c7901933fe9
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of std::iter::FusedIterator Trait for Custom Iterator Implementations: Internal Traversal Iterators Implement Exactsizeiterator Doubleendediterator

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Custom iterator types across lexing, parsing, line indexing, docstring parsing, and rule collection repeatedly provide sequential element traversal.
- Standard iteration consumers may continue polling an iterator after the first terminal signal, potentially triggering undefined behavior or repetitive allocation if the iterator does not guarantee terminal stabilization.
- The standard library provides the std::iter::FusedIterator marker trait to formally contract that once Iterator::next() returns None, all subsequent calls will invariably return None.

## Problem Statement

Custom iterator implementations across parsing, token stream slicing, and rule registration modules risk unpredictable behavior or infinite polling loops if consumers call next() after an initial termination. Without an explicit standard trait contract, callers cannot rely on iterator exhaustion guarantees without wrapping every iterator instance in a fuse adapter.

## Decision

- **R-AB08D7F2-001** SHOULD: Internal traversal iterators SHOULD implement ExactSizeIterator or DoubleEndedIterator alongside std::iter::FusedIterator whenever the underlying collection length or reverse traversal is deterministically bounded.

## Policy Block

In scope:

- Custom iterator structs and collections providing sequential item traversal across parsing, linting, and rule registry modules

Out of scope:

- External library iterators that already satisfy fusion contracts
- One-off closure generators that do not expose dedicated iterator types

Exceptions:

- **EXC-20-001** An iterator wraps an external non-fused stream whose termination guarantee cannot be verified statically
  Approval: Architectural Review
  Documentation: Document the unbounded or non-fused upstream behavior in the iterator declaration comments

## Rationale

- Implementing std::iter::FusedIterator guarantees safe exhaustion behavior for downstream consumers without runtime overhead.
- Providing a standardized iterator contract across lexical analysis, comment extraction, and rule registries ensures behavioral consistency across core modules.
- Eliminates the requirement for defensive call-site iterator fusion, reducing cognitive and runtime overhead.

## Consequences

Positive:

- Callers can safely invoke next() repeatedly after exhaustion without defensive adapter wrapping.
- Strong adherence to standard library traversal conventions improves interoperability across parsing and linting pipelines.
- Zero-cost abstraction enforced at compile time without runtime performance penalty.

Negative:

- Requires boilerplate trait implementation for all custom iterator definitions.
- Developers must carefully verify that state machines permanently latch to an exhausted state upon emitting None.

## Alternatives

- Rely exclusively on caller-side fuse adapter wrapping at traversal call sites (rejected)
  Rejected because: Shifts exhaustion safety responsibility to consumers, leading to defensive code duplication and potential bugs when omitted
  When valid: When iterating over untrusted third-party streams that cannot be extended with trait implementations
- Standard Iterator implementation without std::iter::FusedIterator marker trait (rejected)
  Rejected because: Leaves iterator exhaustion behavior unspecified at the type level, preventing compile-time optimizations and contract enforcement
  When valid: When an iterator state machine intentionally resets or yields values after returning None

## Risks

- Custom iterator logic might accidentally yield a non-None item after returning None, violating the FusedIterator contract
  Mitigation: Include unit tests asserting that repeated next() calls after initial exhaustion consistently return None
  Owner: Engineering Team
- Increased cognitive overhead for new contributors unfamiliar with standard library iterator contracts
  Mitigation: Establish code review checklists and automated linting to flag iterator implementations lacking FusedIterator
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
- Ensure that the iterator struct maintains an explicit exhausted state flag or leverages underlying fused iterator properties to maintain idempotency after returning None.
- When wrapping existing standard slice iterators, FusedIterator can be implemented directly with an empty block as the underlying iterator already guarantees fusion.

## Continuation Context

Verify commands:

- Discover the repository build script from the project manifest and run the primary test suite targeting custom iterator implementations.
- Locate and execute the static analysis script configured in the repository to verify trait implementation coverage.

Accept when:

- All unit tests covering custom iterator state transitions and post-exhaustion next() calls pass successfully.
- The project verification suite completes with zero warnings or errors across all modules defining custom iterators.

## Enforcement

- Verified by: Continuous integration test suites executing iterator exhaustion regression tests
- Verified by: Pull request code reviews validating std::iter::FusedIterator implementation on new custom iterator types
- Violation handling: Merge blockage for pull requests introducing custom iterators without std::iter::FusedIterator
- Violation handling: Creation of remediation tasks to add FusedIterator implementations to non-compliant traversal structs
- Exception process: Submit an architectural exception request detailing why the custom iterator exhibits cyclical or resetting behavior.
- Exception process: Require sign-off from engineering leads prior to merging non-fused iterator structs.
