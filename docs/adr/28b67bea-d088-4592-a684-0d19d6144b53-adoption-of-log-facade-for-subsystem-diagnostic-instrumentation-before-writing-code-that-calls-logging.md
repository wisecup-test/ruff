---
version: 2
name: 28b67bea-d088-4592-a684-0d19d6144b53-adoption-of-log-facade-for-subsystem-diagnostic-instrumentation-before-writing-code-that-calls-logging
description: "Adoption of log Facade for Subsystem Diagnostic Instrumentation: Before Writing Code That Calls Logging"
metadata:
  actual:
    adr_id: 28b67bea-d088-4592-a684-0d19d6144b53
    status: accepted
    candidate_group_id: 51a518d2-a1c0-433a-8e62-1c764ea31708
    evidence:
      source: deep
  scope:
    root: crates/ruff_workspace
    paths:
      - src/**
---

# Adoption of log Facade for Subsystem Diagnostic Instrumentation: Before Writing Code That Calls Logging

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_workspace`

Applies to:
- `src/**`

## Context

- Workspace configuration discovery, rule table resolution, and file path exclusion involve multi-step hierarchical lookups and complex fallback logic.
- Diagnosing incorrect rule selections or unexpected path exclusions requires detailed runtime visibility into resolution passes.
- Shared library modules must not mandate or initialize a concrete logging collector implementation that could conflict with host binary configurations.

## Problem Statement

Resolving hierarchical workspace configurations and file exclusions requires detailed diagnostic instrumentation during development and troubleshooting, but direct stream printing couples library crates to specific runtime output mechanisms and prevents consumer control over log levels.

## Decision

- **R-28B67BEA-001** MUST: Before writing code that calls the logging library, the consumer MUST inspect the repository lock artifact to determine the exact resolved version of the logging facade dependency and verify API compatibility against official documentation.

## Policy Block

In scope:

- All workspace configuration parsing, rule selection resolution, and file traversal subsystems within library crates.

Out of scope:

- Top-level binary entry points responsible for initializing and configuring global logger collector backends.

## Rationale

- Using the log facade establishes a clean boundary between diagnostic instrumentation within library crates and the logging collector configured by the host application.
- Emitting debug events at key branching points in configuration resolution provides deterministic traceability for rule selection overrides and path exclusions.
- Standardizing on the log facade prevents duplicate logger registration conflicts across the workspace.

## Consequences

Positive:

- Decouples internal library routines from concrete logging collector implementations, enabling embedding across various CLI and language server environments.
- Provides granular operational observability into configuration resolution, exclusion matching, and rule selection without polluting production output.
- Permits runtime level filtering without requiring code recompilation or structural alterations.

Negative:

- High-frequency debug statements in performance-critical path traversal loops can introduce minor CPU branch overhead when disabled.
- Diagnostic messages depend on external host applications properly configuring a compatible logger collector backend to capture runtime traces.

## Alternatives

- Direct standard output and standard error stream printing (rejected)
  Rejected because: Tightly couples library routines to standard terminal streams, preventing host applications from filtering, redirecting, or suppressing diagnostic output.
  When valid: Valid only in standalone quick exploration utilities that are never consumed as shared library modules.
- Direct dependency on a concrete logging collector backend implementation (rejected)
  Rejected because: Forces downstream consumers and embedding applications into a specific logging implementation and configuration framework, causing global logger registration collisions.
  When valid: Valid only in final binary entry points responsible for initializing the root logging collector.

## Risks

- Excessive formatting of complex data structures in debug log calls can degrade file traversal performance.
  Mitigation: Keep debug message arguments lazy and avoid heavy collection formatting inside tight file traversal loops unless debug level is active.
  Owner: engineering team
- Diagnostic log statements might expose sensitive user environment variables or file paths in error diagnostics.
  Mitigation: Sanitize configuration values and path strings prior to logging to prevent leaking sensitive credentials or filesystem artifacts.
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
- Callers should evaluate expensive string allocations or formatting operations lazily or guard them by checking if the corresponding log level is enabled.
- Ensure that sensitive user data or secret environment variables are never passed into debug logging statements during configuration parsing.

## Continuation Context

Verify commands:

- Find and invoke the repository test runner script to verify that diagnostic logging does not alter test assertion outcomes.
- Execute the project static linter script to ensure no direct standard output printing statements exist in library modules.

Accept when:

- All subsystem test suites pass verification with diagnostic logging enabled without runtime panics or stream corruption.
- Static analysis and lint checks verify that all diagnostic logging invocations route exclusively through the logging facade rather than direct standard output streams.

## Enforcement

- Verified by: Automated static analysis checks in the continuous integration pipeline that fail on unauthorized standard stream writes in library crates.
- Verified by: Peer review of architectural contributions to workspace configuration and file resolution subsystems.
- Violation handling: Merge requests that write diagnostic output to standard output or standard error directly will be blocked by continuous integration checks.
- Violation handling: Violations detected during code review must be refactored to use the facade logging macros prior to approval.
- Exception process: Exceptions for direct stream printing or custom observability hooks require review and sign-off by the workspace architecture team.
- Exception process: Approved exceptions must be documented in subsystem module comments with explicit justification for bypassing the logging facade.
