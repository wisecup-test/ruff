---
version: 2
name: 3ac4e459-33be-435c-88be-6a23373db25c-tracing-diagnostic-event-logging-and-filtered-test-initialization-diagnostic-discrepancy-notifications-within-evaluation-routines
description: "tracing Diagnostic Event Logging and Filtered Test Initialization: Diagnostic Discrepancy Notifications Within Evaluation Routines"
metadata:
  actual:
    adr_id: 3ac4e459-33be-435c-88be-6a23373db25c
    status: accepted
    candidate_group_id: 499998a2-a544-46d1-9259-623ec9b50234
    evidence:
      source: deep
  scope:
    root: crates/ruff_benchmark
    paths:
      - benches/**
---

# tracing Diagnostic Event Logging and Filtered Test Initialization: Diagnostic Discrepancy Notifications Within Evaluation Routines

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_benchmark`

Applies to:
- `benches/**`

## Context

- Performance evaluation and benchmark routines require non-disruptive feedback when observed diagnostic metrics deviate from configured baselines.
- Structured event emission allows developers to detect opportunities to tighten expected diagnostic counts without halting long-running benchmark runs.
- Configurable test logging filters enable suppressing operational log noise while preserving targeted warning signals.

## Problem Statement

Benchmark harnesses and diagnostic evaluation suites need an operational mechanism to notify developers of baseline discrepancies without halting execution or polluting output streams with unstructured text.

## Decision

- **R-3AC4E459-001** MUST: Diagnostic discrepancy notifications within evaluation routines MUST emit structured warning events via the tracing logging framework rather than terminating execution or writing to raw standard output streams.

## Policy Block

In scope:

- Performance benchmarks, diagnostic test harnesses, and evaluation suites within workspace packages.

Out of scope:

- Production runtime query engines and core compilation paths where alternative diagnostic reporting mechanisms apply.

## Rationale

- Emitting warning events through tracing preserves structured context and integrates with workspace observability standards.
- Filtering log output via environment-controlled initialization prevents diagnostic logging from degrading benchmark execution performance.
- Non-fatal warnings allow benchmarks to complete while signaling maintenance opportunities for baseline metrics.

## Consequences

Positive:

- Structured diagnostic warnings provide actionable telemetry without disrupting benchmark completion.
- Dynamic filtering prevents log pollution and measurement distortion during performance testing.
- Logging configurations remain consistent with workspace observability conventions.

Negative:

- Passive warning events can be overlooked if automated monitoring does not inspect log streams.
- Benchmark infrastructure incurs a dependency on structured logging subscriber initialization.

## Alternatives

- Direct Standard Error Stream Output (rejected)
  Rejected because: Unstructured standard error writes bypass centralized log formatting, filtering, and telemetry collection pipelines.
  When valid: Valid only in standalone command-line scripts lacking logging framework dependencies.
- Hard Assertion Panic on Baseline Discrepancy (rejected)
  Rejected because: Aborting execution on non-critical diagnostic baseline reductions interrupts benchmark throughput and prevents comparative analysis.
  When valid: Valid when strict regression boundaries must halt automated verification pipelines immediately.

## Risks

- Log volume overhead during high-frequency benchmark runs could distort wall-time measurements.
  Mitigation: Use filtered subscriber initialization to ensure logging output is suppressed or emitted only on discrepancy conditions.
  Owner: engineering team
- Non-fatal warnings may be overlooked if test execution outputs are not monitored.
  Mitigation: Incorporate log capture verification into automated continuous integration workflows.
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
- Configure logging subscriber filters through environment variables so diagnostic verbosity can be adjusted dynamically during execution.
- Ensure warning messages emitted via tracing supply structured fields rather than unstructured concatenated strings to facilitate downstream log aggregation.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the benchmark suite to verify diagnostic warning emission.
- Discover the linter configuration and run code verification checks across the repository to ensure logging calls conform to standards.

Accept when:

- The benchmark harness executes cleanly and emits structured warnings via tracing when diagnostic counts diverge from baselines.
- Logging subscriber filter initialization correctly respects the designated environment variable configuration.

## Enforcement

- Verified by: Automated continuous integration checks inspecting logging macro invocations and benchmark outputs.
- Verified by: Peer review of benchmark harness modifications.
- Violation handling: Code reviews reject direct writes to standard output or standard error streams in benchmark harnesses.
- Violation handling: Uncaught logging regressions are flagged during continuous integration runs.
- Exception process: Exceptions require documented justification and approval by the engineering team.
