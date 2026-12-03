---
version: 2
name: ffc1b206-99d1-47e0-a78f-9cd4b1cd37ea-public-binary-resolution-contract-via-find-ruff-bin-and-ruffnotfound-ruffnotfound-exception-class-subclass-filenotfounderror-maintain
description: "Public Binary Resolution Contract via find_ruff_bin and RuffNotFound: Ruffnotfound Exception Class Subclass Filenotfounderror Maintain"
metadata:
  actual:
    adr_id: ffc1b206-99d1-47e0-a78f-9cd4b1cd37ea
    status: accepted
    candidate_group_id: cf712404-a36d-4b9f-bd09-c22da4a8dc52
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - python/ruff/**
---

# Public Binary Resolution Contract via find_ruff_bin and RuffNotFound: Ruffnotfound Exception Class Subclass Filenotfounderror Maintain

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `python/ruff/**`

## Context

- Programmatic invocations of compiled executables require consistent discovery across distinct operating platforms and virtual environments.
- Direct dependency on system search paths can result in unhandled operating system errors or execution of incompatible binaries when targets are absent.
- Establishing an explicit public contract isolates runtime platform path inspection from upstream consuming modules.

## Problem Statement

External consumers integrating with runtime executables face inconsistent behavior and ambiguous operating system exceptions when target binaries are missing, relocated, or packaged across varying platform directory structures without a standardized resolution API.

## Decision

- **R-FFC1B206-001** MUST: The RuffNotFound exception class MUST subclass FileNotFoundError to maintain semantic consistency with platform-level file resolution exceptions.

## Policy Block

In scope:

- Public API boundaries requiring programmatic resolution of the underlying executable path.
- Module contracts handling missing executable conditions across runtime environments.

Out of scope:

- Internal execution routines where binary paths have already been validated.
- Direct system shell invocations managed outside runtime application logic.

## Rationale

- Exposing find_ruff_bin as a dedicated public contract encapsulates platform-specific path construction and executable suffix discovery within a single boundary.
- Subclassing FileNotFoundError via RuffNotFound provides a typed domain exception while remaining backwards-compatible with standard exception handlers expecting file resolution failures.
- Deduplicating examined paths during resolution avoids repetitive filesystem inspection across candidate environment directories.

## Consequences

Positive:

- Provides a deterministic public interface for locating binaries across diverse execution environments.
- Simplifies error handling for consumers by supplying a specific domain exception for missing binaries.
- Encapsulates platform configuration details away from calling application code.

Negative:

- Introduces maintenance overhead for tracking platform-specific executable extensions and directory schemes.
- Couples caller error handling to the exported exception contract.

## Alternatives

- Relying on standard system path search without a dedicated wrapper interface (rejected)
  Rejected because: Fails to account for platform-specific script installation locations and produces generic unhandled environment errors.
  When valid: When binaries are guaranteed to be globally installed on standard system search paths in controlled container environments.
- Raising generic system runtime exceptions on binary resolution failure (rejected)
  Rejected because: Prevents calling applications from distinguishing binary absence from other environmental or permission faults.
  When valid: When binary absence is fatal to the entire runtime process and requires immediate termination.

## Risks

- Changes in platform runtime directory configurations may cause false negative resolution results.
  Mitigation: Query platform runtime configuration APIs dynamically and maintain fallback path inspection logic.
  Owner: engineering team
- Upstream callers may bypass the public contract and implement inconsistent discovery mechanisms.
  Mitigation: Document the public API contract as the sole supported entry point and enforce usage via static inspection.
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
- Inspect runtime environment configuration dictionaries to determine active script directories and executable suffix variables prior to filesystem querying.
- Maintain an internal collection of visited paths during candidate evaluation to avoid redundant filesystem checks.

## Continuation Context

Verify commands:

- Discover and run the project test runner to execute unit test suites covering binary discovery and exception handling.
- Discover and execute the project contract validation suite to ensure public exports remain stable.

Accept when:

- Verification test suites pass confirming that find_ruff_bin returns valid executable paths when present.
- Verification test suites pass confirming that RuffNotFound is raised with inspected candidate paths when the target executable is absent.

## Enforcement

- Verified by: Continuous integration test pipelines executing public API contract test suites across target platforms.
- Verified by: Code review checks validating that external calls route through the designated resolution interface.
- Violation handling: Pull requests bypassing the resolution interface or exposing raw operating system errors are blocked until compliant contracts are used.
- Exception process: Exceptions require formal architectural review documenting why the standard resolution interface cannot discover the required target.
