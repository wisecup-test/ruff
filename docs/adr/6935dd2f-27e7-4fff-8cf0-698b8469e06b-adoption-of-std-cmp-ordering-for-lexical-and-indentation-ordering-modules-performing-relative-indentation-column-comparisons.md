---
version: 2
name: 6935dd2f-27e7-4fff-8cf0-698b8469e06b-adoption-of-std-cmp-ordering-for-lexical-and-indentation-ordering-modules-performing-relative-indentation-column-comparisons
description: "Adoption of std::cmp::Ordering for Lexical and Indentation Ordering: Modules Performing Relative Indentation Column Comparisons"
metadata:
  actual:
    adr_id: 6935dd2f-27e7-4fff-8cf0-698b8469e06b
    status: accepted
    candidate_group_id: 485c64ba-cfbf-4321-b680-4d2c955d85f7
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_parser
    paths:
      - src/**
---

# Adoption of std::cmp::Ordering for Lexical and Indentation Ordering: Modules Performing Relative Indentation Column Comparisons

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_parser`

Applies to:
- `src/**`

## Context

- The lexical analyzer and parser require deterministic evaluation of token positions and indentation levels across source files.
- Indentation comparison involves mixed whitespace structures where tabs and spaces must be evaluated for equality, precedence, or incompatibility.
- Using ad-hoc integer comparisons or custom indicator enums creates fragmented comparison semantics across parser components.
- The codebase establishes standard three-way ordering by utilizing std::cmp::Ordering across lexer indentation routines and token range validations.

## Problem Statement

Lexical analysis and parsing require consistent, type-safe comparison of source positions, token boundaries, and indentation depths. Ad-hoc comparison strategies such as returning signed integers or distinct boolean predicates lead to inconsistent error handling, ambiguous ordering outcomes, and code duplication across parser modules. A unified comparison model is necessary to standardize relative ordering logic and handle partial or incompatible ordering conditions reliably.

## Decision

- **R-6935DD2F-001** MUST: Modules performing relative indentation or column comparisons MUST return std::cmp::Ordering wrapped in a Result when comparison between mixed indentation characters cannot be determined.

## Policy Block

In scope:

- Source code components performing lexical analysis, token stream positioning, or indentation level comparison.
- Interfaces evaluating relative precedence or ordering between syntactic constructs.

Out of scope:

- Binary boolean validations that do not involve relative ordering or precedence.
- Performance-critical inner byte scanning loops where single-byte equality checks suffice.

Exceptions:

- **EXC-20-001** Low-level byte scanning routines require branchless primitive comparisons for raw ASCII delimitation.
  Approval: Architecture review by parser core maintainers.
  Documentation: Document the performance rationale and benchmark validation in module documentation.

## Rationale

- std::cmp::Ordering provides standard tri-state comparison semantics that seamlessly integrate with standard library collection algorithms and comparison traits.
- Using an established enum avoids defining duplicate custom comparison types across lexer and parser submodules.
- Wrapping std::cmp::Ordering in a Result allows explicit representation of invalid or incompatible indentation states without runtime panic.

## Consequences

Positive:

- Uniform comparison semantics across all indentation and lexical ordering logic.
- Direct interoperability with sorting, binary searching, and standard ordering traits.
- Clear distinction between valid relative ordering and incompatible comparison states.

Negative:

- Slight verbosity compared to primitive numeric comparison operators.
- Call sites comparing complex structures must handle potential fallible comparison wrappers.

## Alternatives

- Custom tri-state enumeration defined within the parser crate (rejected)
  Rejected because: Creates unnecessary type fragmentation and lacks direct interoperability with standard library sorting and ordering abstractions.
  When valid: Only when domain-specific comparison metadata must accompany the ordering result.
- Primitive signed integer comparison returning negative, zero, or positive numbers (rejected)
  Rejected because: Lacks type safety, allows arbitrary numeric values, and obscures semantic intent compared to named enumeration variants.
  When valid: When interfacing directly with external foreign function interfaces.

## Risks

- Misinterpreting incompatible indentation levels as equal when unwrapping fallible comparison results.
  Mitigation: Enforce thorough unit testing covering mismatched tab and space hierarchies with snapshot testing.
  Owner: Parser engineering team
- Inconsistent adoption where legacy or new helpers use primitive inequality checks instead of standard ordering.
  Mitigation: Automate linting and static analysis checks to flag ad-hoc comparison helper functions across the workspace.
  Owner: Parser engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When implementing comparison functions on domain models, expose fallible comparison methods returning a Result containing std::cmp::Ordering if input values can be structurally incompatible.
- Align custom comparison return values with standard ordering traits where total ordering is guaranteed, preserving standard ordering variant semantics.

## Continuation Context

Verify commands:

- Discover the workspace test runner from repository configuration and execute the unit test suite verifying indentation and token ordering.
- Run repository linting and static analysis checks to ensure all comparison helpers conform to standard library ordering conventions.

Accept when:

- Unit tests for indentation comparison pass across all combinations of tabs, spaces, and boundary column offsets.
- Parser and lexer test suites execute without regression across token range and ordering assertions.

## Enforcement

- Verified by: Automated continuous integration test runs executing unit tests and snapshot suites.
- Verified by: Peer code review verifying adherence to std::cmp::Ordering in new parser modules.
- Violation handling: Pull requests introducing ad-hoc comparison enums or raw signed integer comparison methods are rejected during code review.
- Exception process: Submit an architectural review request detailing the performance profiling evidence justifying an alternative comparison strategy.
