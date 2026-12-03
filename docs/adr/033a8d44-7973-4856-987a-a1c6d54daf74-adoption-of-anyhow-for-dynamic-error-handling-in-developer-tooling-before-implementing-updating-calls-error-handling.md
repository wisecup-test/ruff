---
version: 2
name: 033a8d44-7973-4856-987a-a1c6d54daf74-adoption-of-anyhow-for-dynamic-error-handling-in-developer-tooling-before-implementing-updating-calls-error-handling
description: "Adoption of anyhow for Dynamic Error Handling in Developer Tooling: Before Implementing Updating Calls Error Handling"
metadata:
  actual:
    adr_id: 033a8d44-7973-4856-987a-a1c6d54daf74
    status: accepted
    candidate_group_id: ab6e28b4-e18b-46d2-b139-7089f3eae024
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# Adoption of anyhow for Dynamic Error Handling in Developer Tooling: Before Implementing Updating Calls Error Handling

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_dev`

Applies to:
- `src/**`

## Context

- Internal developer utilities, code generation tasks, and validation suites perform varied filesystem, parsing, and serialization operations that can encounter diverse runtime failures.
- Defining strongly typed custom error enumerations for internal utilities introduces substantial maintenance overhead and boilerplate without providing actionable error recovery paths.
- Developers require a uniform, ergonomic mechanism to propagate contextual errors to entry points and command boundaries without losing source error details.
- Adopting a standardized error handling library enables streamlined early termination and consistent return signatures across command routines and test suites.

## Problem Statement

Developer tooling routines, documentation generators, and test suites across the repository require robust error handling for diverse failure conditions across filesystem I/O, parsing, and data serialization. Authoring bespoke, strongly typed error hierarchies for non-production internal utilities creates repetitive boilerplate and friction, while silent error suppression or raw panics impairs diagnostic debugging and test reliability. A lightweight, standardized error propagation mechanism is required to streamline error handling while preserving comprehensive error context.

## Decision

- **R-033A8D44-001** MUST: Before implementing or updating calls to the error handling library, the consumer MUST inspect the repository dependency manifest and resolution lock artifact to verify the exact resolved version in accordance with repository lock-version grounding.

## Policy Block

In scope:

- Development tooling commands, code generators, and schema export modules.
- Internal verification and synchronization test suites.
- Maintenance scripts performing filesystem I/O, parsing, and string generation.

Out of scope:

- Core library runtime modules and public API crates that require public, strongly typed error variants.
- External integration boundaries where consumers require programmatic error discrimination.

Exceptions:

- **EXC-20-001** A developer tooling module exposes an API consumed by external library crates that demand structured error enum matching.
  Approval: Architecture lead or tooling maintainers
  Documentation: Document the requirement for typed error matching in the module documentation.

## Rationale

- The codebase evidence demonstrates consistent adoption of anyhow across developer utilities, documentation generators, and test suites, replacing boilerplate error hierarchies with unified error propagation.
- Using anyhow::Result across utility functions and verification tests eliminates custom error enum definitions while maintaining detailed failure information and backtrace context.
- The anyhow::bail macro provides clean, concise early exit semantics for assertion and validation failures without resorting to unstructured panics.

## Consequences

Positive:

- Eliminates boilerplate by removing the requirement to define, implement, and maintain custom error types for internal developer tools.
- Standardizes fallible return types across scripts, commands, and tests via a uniform anyhow::Result interface.
- Preserves rich diagnostic context and underlying error chains for runtime failures encountered during generation and synchronization tasks.

Negative:

- Obscures structured error types, preventing callers from programmatically matching on individual failure conditions.
- Introduces a shared third-party dependency for error handling across developer tooling modules.
- Requires developer discipline to attach informative contextual messages when constructing dynamic errors.

## Alternatives

- Bespoke strongly typed error enums with derive macros (rejected)
  Rejected because: Introduces unnecessary boilerplate and rigid variant hierarchies for internal commands and generators where callers do not programmatically discriminate between failure types.
  When valid: Public library crates and API surfaces where client code must programmatically inspect and handle distinct failure variants.
- Standard library panic-on-failure approach (rejected)
  Rejected because: Terminates execution abruptly without allowing graceful cleanup, structured reporting, or test assertion aggregation.
  When valid: Inviolable internal invariant violations indicating unrecoverable defects in logic.

## Risks

- Developers might use unstructured error propagation in public API crates where callers require strongly typed error inspection.
  Mitigation: Strictly delineate policy scope boundaries and enforce typed errors in public-facing workspace modules during code review and automated linting.
  Owner: tooling and architecture team
- Failure messages propagated via dynamic errors may lack sufficient context to pinpoint root causes.
  Mitigation: Encourage descriptive context annotation at error origination sites and during error forwarding.
  Owner: tooling and architecture team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When constructing new developer utilities or code generation commands, import anyhow::Result as the canonical return type for main entry points and fallible helper routines.
- Utilize anyhow::bail to signal invalid arguments, missing artifacts, or unfulfilled prerequisites with clear diagnostic text.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution command from repository configuration and run all developer tooling verification suites.
- Locate and execute the repository static analysis and linting command to ensure no prohibited custom error enums or unhandled panics exist in developer utility modules.

Accept when:

- All developer tooling commands and verification tests compile successfully and return standard error results without unhandled panics.
- All fallible operations in utility modules propagate errors using anyhow::Result and terminate cleanly when errors occur.

## Enforcement

- Verified by: Continuous integration test workflows executing all developer command test suites.
- Verified by: Peer code reviews auditing error handling patterns and return types in developer utility modules.
- Violation handling: Pull requests introducing custom error enums in internal utility modules or unhandled panics will be flagged during review and blocked until converted to the standard error handling pattern.
- Exception process: Submit an architectural review request detailing the necessity for typed error discrimination in the affected module, obtaining sign-off from tooling maintainers.
