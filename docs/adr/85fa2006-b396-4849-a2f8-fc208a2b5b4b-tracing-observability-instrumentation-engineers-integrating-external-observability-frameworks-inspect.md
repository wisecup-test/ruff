---
version: 2
name: 85fa2006-b396-4849-a2f8-fc208a2b5b4b-tracing-observability-instrumentation-engineers-integrating-external-observability-frameworks-inspect
description: "tracing Observability Instrumentation: Engineers Integrating External Observability Frameworks Inspect"
metadata:
  actual:
    adr_id: 85fa2006-b396-4849-a2f8-fc208a2b5b4b
    status: accepted
    candidate_group_id: aba5cbef-ff2a-4dd3-bcdd-49494607e143
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# tracing Observability Instrumentation: Engineers Integrating External Observability Frameworks Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Operational diagnostics during range-restricted code formatting require targeted level-based event filtering to avoid runtime degradation.
- Syntax tree traversal and comment placement logic heavily rely on source text offsets to position formatted trivia without telemetry overhead.
- Evidence indicates tracing framework primitives appear within range formatting while general traversal modules remain decoupled from operational tracing.

## Problem Statement

Code formatters operate under extreme latency constraints where general-purpose observability instrumentation across every syntax node traversal introduces unacceptable CPU and memory overhead. The engineering team requires a clear boundary that allows selective diagnostic level filtering for isolated range operations without polluting core abstract syntax tree traversal algorithms with runtime tracing dependencies.

## Decision

- **R-85FA2006-001** MUST: Engineers integrating external observability frameworks MUST inspect the repository lock artifact to resolve the exact dependency version before referencing tracing primitives.

## Policy Block

In scope:

- Range-restricted code formatting and boundary-level diagnostic instrumentation.
- Subsystems where selective execution tracing is required for debugging span calculations.

Out of scope:

- Individual syntax tree node formatters and token trivia positioning rules.
- Core abstract syntax tree definition models and in-memory trivia maps.

## Rationale

- Confining tracing framework dependencies to range-level formatting prevents pervasive overhead across thousands of syntax node traversals.
- Using standardized diagnostic levels ensures that observability data can be selectively enabled in targeted operational environments without runtime cost in default workflows.
- Keeping AST traversal rules strictly focused on text ranges prevents semantic coupling between formatting logic and runtime observability subsystems.

## Consequences

Positive:

- Eliminates instrumentation overhead from performance-critical syntax node formatting loops.
- Enables structured diagnostic inspection via standard level controls when debugging range-restricted formatting.
- Maintains a clean architectural boundary between source range arithmetic and runtime observability.

Negative:

- Provides limited execution visibility into individual node formatting rules when diagnosing deep AST formatting bugs.
- Requires manual inspection of range boundaries rather than automated telemetry across arbitrary syntax subtrees.

## Alternatives

- Pervasive span instrumentation across all AST node formatting implementations (rejected)
  Rejected because: Emitting spans on every syntax element causes severe CPU and memory allocation overhead during formatting runs
  When valid: Benchmarking individual rule performance in dedicated profiling test suites
- Ad-hoc debugging statements writing directly to standard error (rejected)
  Rejected because: Unstructured diagnostic logging lacks level filtering and cannot be integrated into structured observability pipelines
  When valid: Local throwaway prototyping prior to pull request submission

## Risks

- Inadequate diagnostic visibility when debugging complex nested comment placement failures
  Mitigation: Provide isolated snapshot-based debug representations for comment maps in dedicated test harnesses
  Owner: engineering team
- Accidental introduction of tracing macros into inner formatting loops
  Mitigation: Enforce static analysis lint checks restricting observability imports in AST formatting modules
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
- Inspect the workspace dependency manifest to discover the active observability framework and its configured feature flags.
- Verify that diagnostic level filtering is evaluated before constructing expensive formatted strings or diagnostic payloads.

## Continuation Context

Verify commands:

- Discover and run the project's primary test runner to ensure all range formatting and diagnostic tests pass.
- Discover and execute the project's static analysis linter to verify import boundaries across formatting modules.

Accept when:

- All unit and snapshot test suites for range formatting pass without assertion failures.
- Static analysis checks pass without unauthorized observability imports in syntax formatting modules.

## Enforcement

- Verified by: Continuous integration test suite execution.
- Verified by: Automated static analysis import boundary checks.
- Verified by: Peer code review for changes affecting range formatting and diagnostic instrumentation.
- Violation handling: Continuous integration builds fail upon detection of unauthorized observability framework imports.
- Violation handling: Code review blocks merge of pull requests introducing tracing macros into core formatting loops.
- Exception process: Submit an architectural change request detailing the profiling necessity and benchmark results showing negligible latency impact.
