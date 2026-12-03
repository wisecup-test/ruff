---
version: 2
name: 30151aaf-3cea-439a-8b4f-128f4a0a5bcd-source-range-tracing-via-crate-formatter-formatter-formatting-components-use-crate-formatter-source
description: "Source Range Tracing via crate::formatter::Formatter: Formatting Components Use Crate Formatter Source"
metadata:
  actual:
    adr_id: 30151aaf-3cea-439a-8b4f-128f4a0a5bcd
    status: accepted
    candidate_group_id: 6e453877-dfc0-4b23-b4ac-8f12f6061463
    evidence:
      source: deep
  scope:
    root: crates/ruff_formatter
    paths:
      - src/**
---

# Source Range Tracing via crate::formatter::Formatter: Formatting Components Use Crate Formatter Source

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_formatter`

Applies to:
- `src/**`

## Context

- Source code formatting engines require fine-grained location awareness to correlate AST nodes and tokens with original input ranges.
- The internal formatting module crate::formatter::Formatter evaluates starting offsets using source_range.start() and range.start() to track formatting boundaries.
- Static pattern analysis detected these range accessors under tracing concerns, reflecting internal positional tracking within the formatting pipeline.

## Problem Statement

Formatting logic must correlate output tokens with input source positions without imposing heavy operational tracing overhead or leaking formatting-internal range representations across subsystem boundaries.

## Decision

- **R-30151AAF-001** MUST: Formatting components MUST use crate::formatter::Formatter with source_range.start() and range.start() to record and track source range offsets within the formatting pipeline.

## Policy Block

In scope:

- Formatting subsystems handling source span tracking and token layout.
- Internal pipeline stages using crate::formatter::Formatter and source range accessors.

Out of scope:

- External operational telemetry, logging, and distributed tracing systems.
- Non-formatting AST analysis modules that do not perform range offset layout.

## Rationale

- Accessing source_range.start() and range.start() through crate::formatter::Formatter enables deterministic positional tracking without external runtime telemetry overhead.
- Confining range tracking to formatter primitives prevents coupling general observability subsystems with formatting-specific byte offsets.

## Consequences

Positive:

- Provides deterministic source position tracking during code formatting passes.
- Avoids runtime telemetry overhead by keeping range inspections within internal formatter structures.

Negative:

- Couples formatting abstractions directly to starting offset range representations.
- Restricts pattern applicability strictly to internal formatting routines rather than universal tracing.

## Alternatives

- Adopt an external operational tracing framework for tracking formatting offsets (rejected)
  Rejected because: External operational tracing frameworks introduce unacceptable runtime overhead and memory allocations for inner-loop code formatting passes.
  When valid: When diagnostic execution traces across distributed network service boundaries are required.
- Pass full unparsed source buffers without range start queries (rejected)
  Rejected because: Omitting range start tracking prevents accurate token positioning and group layout in the formatter.
  When valid: When formatting whole files monolithically without group-based layout splits.

## Risks

- Potential off-by-one errors or invalid index slicing if source range offsets are evaluated inconsistently.
  Mitigation: Enforce strict offset boundary validation within crate::formatter::Formatter and comprehensive unit test coverage.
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
- Derive source range coordinates via source_range.start() and range.start() directly from the formatting context rather than calculating manual string slices.
- Maintain isolation of crate::formatter::Formatter state to ensure thread-safe and reentrant formatting operations.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the test suite for the formatter module.
- Discover the repository verification script to validate syntax and boundary checks on range offset usage.

Accept when:

- All formatter tests pass cleanly when validating source range offset calculations.
- Source range start queries consistently track node offsets without runtime panics or regression failures.

## Enforcement

- Verified by: Automated continuous integration test suites.
- Verified by: Peer code review of formatter changes.
- Violation handling: Pull request checks fail when tests fail.
- Violation handling: Code review rejection for unauthorized exposure or manual offset indexing.
- Exception process: Submit an architectural review request detailing why alternative positional representations are necessary.
- Exception process: Obtain explicit sign-off from project maintainers before introducing alternative range abstractions.
