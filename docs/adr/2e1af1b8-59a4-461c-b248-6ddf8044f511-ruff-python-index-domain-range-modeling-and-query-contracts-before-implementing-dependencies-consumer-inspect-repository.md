---
version: 2
name: 2e1af1b8-59a4-461c-b248-6ddf8044f511-ruff-python-index-domain-range-modeling-and-query-contracts-before-implementing-dependencies-consumer-inspect-repository
description: "ruff_python_index Domain Range Modeling and Query Contracts: Before Implementing Dependencies Consumer Inspect Repository"
metadata:
  actual:
    adr_id: 2e1af1b8-59a4-461c-b248-6ddf8044f511
    status: accepted
    candidate_group_id: 8bddbcc5-439f-46b2-9c89-ec28dc186555
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_index
    paths:
      - src/**
---

# ruff_python_index Domain Range Modeling and Query Contracts: Before Implementing Dependencies Consumer Inspect Repository

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_index`

Applies to:
- `src/**`

## Context

- Source code analysis requires indexing positional ranges to detect syntactic structures such as multiline spans and interpolated string expressions.
- Raw offset calculations scattered across inspection routines increase maintenance overhead and the risk of off-by-one interval intersection bugs.
- The ruff_python_index module establishes domain models that encapsulate interval evaluation and spatial relationships behind explicit contracts.

## Problem Statement

Ad-hoc interval boundary arithmetic across source analysis routines leads to fragmented range queries, subtle intersection errors, and duplicated offset comparison logic across compiler passes.

## Decision

- **R-2E1AF1B8-001** MUST: Before implementing dependencies or APIs, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency versions.

## Policy Block

In scope:

- Source code interval and range modeling data structures within ruff_python_index.
- Domain entities representing multiline ranges and interpolated string ranges that require spatial intersection or hierarchy resolution.

Out of scope:

- Primitive single-point lexical tokens that do not represent composite or multi-character intervals.
- Data structures outside ruff_python_index that do not participate in source range indexing.

## Rationale

- Encapsulating range querying within domain models such as MultilineRanges provides explicit query contracts like intersects and contains_range, preventing fragmented offset math.
- Deriving standard trait implementations on domain structures guarantees consistent equality, formatting, and structural behaviors across the index.
- Backing ordered range lookups with std::collections::BTreeMap ensures logarithmic complexity for start-offset boundary searches.

## Consequences

Positive:

- Centralized interval query contracts like intersects eliminate repetitive boundary comparison logic.
- Standard derived traits provide consistent value semantics across domain modeling structures.
- Domain encapsulation ensures interval queries remain cohesive and decoupled from specific caller AST representations.

Negative:

- Domain range abstractions require dedicated wrapper types rather than raw numeric tuple slices.
- Ordered map backing introduces heap allocations and traversal overhead compared to flat contiguous arrays for small range counts.

## Alternatives

- Direct inline arithmetic on raw source offset tuples (rejected)
  Rejected because: Exposing raw start and end offset math across consumers leads to logic duplication and elevated risk of off-by-one errors during intersection testing.
  When valid: When modeling isolated, transient coordinate pairs in single-function scopes with no query reuse.
- Unsorted linear collections for range intervals (rejected)
  Rejected because: Linear scans scale poorly for complex source files with numerous nested or multiline intervals, failing to provide efficient boundary lookups.
  When valid: When interval counts are guaranteed to be minimal and ordered tree lookups incur unnecessary overhead.

## Risks

- Performance overhead from tree-based interval lookups when range counts are small.
  Mitigation: Evaluate interval collection density and profile lookup throughput to ensure ordered map overhead remains negligible.
  Owner: engineering team
- Inconsistent boundary handling between inclusive and exclusive intervals across different query methods.
  Mitigation: Enforce standardized contract methods like contains_range and intersects with rigorous boundary condition unit test suites.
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
- Expose public domain query contracts including intersects, contains_range, innermost, and outermost to insulate callers from internal interval representation details.
- Derive standard trait implementations across all range domain structures to maintain idiomatic equality and debugging representations.
- Employ std::collections::BTreeMap when range lookup requires ordered traversal or logarithmic boundary positioning.

## Continuation Context

Verify commands:

- Discover and execute the project test suite covering domain range indexing contracts.
- Discover and execute the static analysis validation suite to verify trait derivations and public contract compliance.
- Discover and run the project formatting and linting suite to ensure compliance with codebase conventions.

Accept when:

- All unit and integration tests covering range querying methods pass successfully without errors.
- Domain range structures implement required derived traits and satisfy public query contracts including intersects and contains_range.
- Repository verification scripts complete with zero failures and zero lint warnings.

## Enforcement

- Verified by: Automated continuous integration pipeline execution across all pull requests.
- Verified by: Peer code review verifying adherence to domain modeling contracts and trait derivations.
- Violation handling: Continuous integration checks block pull requests with failing domain range test suites or lint violations.
- Violation handling: Code review changes requested for pull requests exposing raw interval arithmetic instead of public domain query contracts.
- Exception process: Submit an architectural review request detailing the performance rationale for bypassing domain range query contracts.
- Exception process: Document temporary exceptions with explicit issue tracker references and obtain approval from the core engineering team.
