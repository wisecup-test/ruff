---
version: 2
name: 45a6b132-02b9-412b-864d-20a750ce1f59-std-process-exitcode-adoption-for-process-termination-when-integrating-dependencies-that-govern-process
description: "std::process::ExitCode Adoption for Process Termination: When Integrating Dependencies That Govern Process"
metadata:
  actual:
    adr_id: 45a6b132-02b9-412b-864d-20a750ce1f59
    status: accepted
    candidate_group_id: 24956f6f-c342-46af-9b72-edfef4ca3979
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# std::process::ExitCode Adoption for Process Termination: When Integrating Dependencies That Govern Process

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_dev`

Applies to:
- `src/**`

## Context

- Developer command-line utilities and subcommand runners require consistent signaling of success and failure states to invoking processes.
- Abrupt process termination primitives bypass stack unwinding and cleanup handlers, risking resource leaks and incomplete state persistence.
- Standardizing on std::process::ExitCode across entrypoints ensures that execution status is communicated uniformly without bypassing language runtime cleanup semantics.

## Problem Statement

Developer tooling subcommands require a uniform convention for process termination. Divergent approaches—such as calling immediate process abort primitives, propagating unformatted errors, or relying on arbitrary numeric status codes—prevent deterministic cleanup, complicate boundary verification, and obscure process execution status.

## Decision

- **R-45A6B132-001** MUST: When integrating dependencies that govern process execution or command handling, developers MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version.

## Policy Block

In scope:

- Top-level command entrypoints and developer subcommand handlers responsible for returning process exit status.
- CLI execution interfaces that adapt internal command results to operating system process statuses.

Out of scope:

- Internal transformation routines, parser implementations, and domain logic that communicate errors via domain Result types.
- Library functions that are not intended to serve as top-level command boundaries.

## Rationale

- Returning std::process::ExitCode allows destructors and cleanup routines to execute normally during call stack unwinding prior to process exit.
- Adopting a standardized termination type across entrypoints establishes predictable exit status semantics across all tooling commands.
- Decoupling diagnostic reporting from process exit signaling ensures error messages are emitted to standard streams before the exit code is delivered.

## Consequences

Positive:

- Ensures clean resource deallocation and deterministic stack unwinding across all command boundaries.
- Provides uniform status signaling compatible with standard orchestration environments and process supervisors.
- Facilitates testing command exit behavior within unit test harnesses without spawning isolated operating system processes.

Negative:

- Requires an explicit mapping layer at command entrypoints to translate internal domain error types into std::process::ExitCode.
- Restricts subcommands from returning arbitrary custom exit code integers on platforms where non-standard values were previously expected.

## Alternatives

- Direct invocation of immediate process exit functions (rejected)
  Rejected because: Immediate process abort functions bypass destructor execution and stack unwinding, risking resource leaks or corrupted temporary state.
  When valid: Only permissible in critical panic or crash handlers where state corruption makes unwinding unsafe.
- Returning raw integers or unformatted error types directly from root entrypoints (rejected)
  Rejected because: Leads to inconsistent exit codes and couples diagnostic error strings directly to host process return values.
  When valid: Acceptable in small exploratory prototype scripts with no downstream automation dependencies.

## Risks

- Suppression of actionable error context when converting rich domain error types into binary or coarse exit codes.
  Mitigation: Emit full diagnostic messages to configured logging or standard error sinks immediately prior to exit code conversion.
  Owner: engineering team
- Inadvertently returning success exit status when one step in a multi-step command fails.
  Mitigation: Aggregate operational results explicitly across all execution steps before returning the final exit status.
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
- Implement exit code translation as an explicit adapter layer at the outermost boundary of each command runner.
- Ensure logging infrastructure and output formatters flush all buffered output before returning std::process::ExitCode from the entrypoint.

## Continuation Context

Verify commands:

- Discover the project build and static analysis runner from repository configuration and execute it to verify clean compilation across all command entrypoints.
- Execute the repository test suite using the discovered test runner to confirm that command exit code mappings and boundary assertions pass.

Accept when:

- All command-line entrypoint functions return std::process::ExitCode without invoking immediate process abort primitives.
- The project test suite passes with zero failures reported by the discovered test runner.

## Enforcement

- Verified by: Automated continuous integration pipelines validating clean build and test execution.
- Verified by: Pull request code reviews inspecting entrypoints for compliance with structured exit code returns.
- Violation handling: Pull requests introducing direct process abort calls or arbitrary exit integer returns in subcommands will be rejected.
- Violation handling: Identified non-compliant entrypoints must be refactored to return std::process::ExitCode.
- Exception process: Submit an architecture review request justifying why an uncatchable process abort is strictly required for the specific operational scenario.
