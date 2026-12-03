---
version: 2
name: 7d2fc1dd-e5cd-495c-bf60-14d4cddc1e8f-adoption-of-the-log-facade-for-subsystem-logging-before-integrating-calling-logging-facade-macros
description: "Adoption of the log Facade for Subsystem Logging: Before Integrating Calling Logging Facade Macros"
metadata:
  actual:
    adr_id: 7d2fc1dd-e5cd-495c-bf60-14d4cddc1e8f
    status: accepted
    candidate_group_id: 2b150f3a-f674-4efe-b2e3-29b5e5b5fe6a
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of the log Facade for Subsystem Logging: Before Integrating Calling Logging Facade Macros

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Subsystems across the codebase require diagnostic signaling and debugging output without coupling internal modules to concrete logging implementations or terminal formatters.
- Internal analysis components encounter non-fatal anomalies, syntax discrepancies, and configuration issues that need to be recorded during execution without aborting evaluation.
- Emitting direct terminal output from deep within library components pollutes consumer stdout and breaks machine-readable structured output streams.
- Decoupling logging calls from log capture infrastructure enables callers and test suites to capture, redirect, or discard diagnostic messages independently.

## Problem Statement

Internal compiler and linter modules need a standardized mechanism to record operational warnings and diagnostic trace events during analysis without introducing direct coupling to concrete runtime log sinks, terminal formatters, or structured serialization pipelines.

## Decision

- **R-7D2FC1DD-001** MUST: Before integrating or calling logging facade macros, the consumer MUST inspect the repository lock artifact to determine the exact resolved version of the logging facade dependency and verify API compatibility.

## Policy Block

In scope:

- Internal parser, AST checker, configuration validator, and diagnostic serialization modules.
- Library crates requiring decoupled operational logging and diagnostic traces.

Out of scope:

- Final structured diagnostic messages intended for primary end-user output.
- Performance-critical tight loops where logging facade overhead cannot be tolerated.

Exceptions:

- **EXC-46-001** A dedicated terminal presentation component is explicitly tasked with writing interactive UI elements directly to standard error.
  Approval: Architecture review from subsystem maintainers.
  Documentation: Document exception in the module-level documentation explaining the requirement for direct stream access.

## Rationale

- Adopting the log facade separates event generation from log handling, allowing downstream consumers, CLI drivers, and test runners to configure log filtering and formatting externally.
- Evidence across multiple subsystem modules demonstrates consistent use of log::warn and log::debug for reporting non-fatal anomalies and execution state.
- Using a standardized logging facade prevents scattered, uncoordinated writes to standard streams that corrupt machine-readable outputs such as structured diagnostic formats.

## Consequences

Positive:

- Uniform logging conventions across core modules simplify debugging and diagnostics aggregation.
- Library modules remain agnostic of execution environments, runtime loggers, and formatters.
- Structured diagnostic outputs remain uncontaminated by stray terminal prints.

Negative:

- Logging calls incur minimal runtime evaluation overhead even when log levels are inactive unless explicitly guarded.
- Developers must coordinate appropriate log subscriber initialization at the application entrypoint to observe emitted logs.

## Alternatives

- Direct Standard Error Writing (rejected)
  Rejected because: Writing directly to standard error bypasses log level filtering and interferes with machine-readable serialization formats.
  When valid: Only in standalone demonstration scripts or early prototyping.
- Custom Internal Event Dispatcher (rejected)
  Rejected because: Creating a bespoke dispatch mechanism adds maintenance overhead and duplicates existing ecosystem logging abstractions.
  When valid: When unique asynchronous tracing requirements exceed standard facade capabilities.

## Risks

- Uninitialized log subscribers in consumer environments cause diagnostic messages to be silently dropped.
  Mitigation: Document consumer subscriber initialization requirements and provide test harnesses that verify log output capture.
  Owner: engineering team
- Excessive debug logging in hot execution paths could degrade analysis performance.
  Mitigation: Enforce lazy evaluation for formatted arguments and restrict debug-level logging to non-critical loops.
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
- Identify modules handling non-fatal parsing, serialization, or syntax edge cases and ensure warnings route through log::warn.
- Configure test harnesses with appropriate log capturing facilities to assert on diagnostic log emissions where necessary.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the test suite across affected subsystem crates.
- Discover and run the project code verification workflow to validate clean compilation without unused logging imports.

Accept when:

- All unit and integration tests pass across the affected subsystem modules.
- Static verification succeeds with zero warnings concerning logging macro invocations or missing dependencies.

## Enforcement

- Verified by: Automated CI validation checks running the project test suite and linter.
- Verified by: Peer review on pull requests touching internal logging call sites.
- Violation handling: Pull requests containing direct standard stream writes in library code are blocked pending migration to the logging facade.
- Violation handling: Unused or malformed log invocations fail static analysis checks in CI.
- Exception process: Submit an exception request documented in code review describing why direct stream writing or alternative logging is required, subject to subsystem maintainer approval.
