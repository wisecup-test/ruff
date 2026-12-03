---
version: 2
name: 5039a806-bcd0-425d-b0b4-76272763e69c-ruff-native-binary-resolution-and-execution-wrapper-adoption-runtime-wrapper-dynamically-resolve-ruff-executable
description: "Ruff Native Binary Resolution and Execution Wrapper Adoption: Runtime Wrapper Dynamically Resolve Ruff Executable"
metadata:
  actual:
    adr_id: 5039a806-bcd0-425d-b0b4-76272763e69c
    status: accepted
    candidate_group_id: 71ee2341-04ef-4874-a5a8-4af675036a7f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - python/ruff/**
---

# Ruff Native Binary Resolution and Execution Wrapper Adoption: Runtime Wrapper Dynamically Resolve Ruff Executable

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `python/ruff/**`

## Context

- The project integrates Ruff to deliver executable command-line capabilities through an entrypoint wrapper.
- Host execution environments vary in directory layouts, requiring dynamic location resolution for compiled binaries.
- Execution wrappers must forward user-supplied arguments and return codes transparently to maintain standard CLI behavior.

## Problem Statement

Executing compiled CLI binaries across diverse operating environments requires resilient binary discovery and faithful process delegation without compromising argument integrity or return codes.

## Decision

- **R-5039A806-001** MUST: The runtime wrapper MUST dynamically resolve the Ruff executable via find_ruff_bin rather than relying on hardcoded filesystem paths.

## Policy Block

In scope:

- CLI wrapper modules providing execution entrypoints for Ruff.
- Subsystems resolving native executable binaries within runtime environments.

Out of scope:

- Direct invocation of native binaries outside runtime entrypoints.
- Unrelated library and framework runtime dependencies.

## Rationale

- Resolving binaries via find_ruff_bin guarantees portability across operating systems and installation directory layouts.
- Subprocess delegation directly propagates execution return codes and argument vectors, ensuring behavioral parity with standalone binaries.
- Explicit RuffNotFound signaling prevents silent failures and provides unambiguous error status.

## Consequences

Positive:

- Decouples runtime invocation from platform-specific installation directory structures.
- Preserves complete command-line argument fidelity and process return codes without intermediate parsing.
- Encapsulates binary resolution failures into clean runtime exceptions.

Negative:

- Spawning child processes introduces invocation overhead compared to direct in-process execution.
- Executable discovery logic must account for differing platform script directories and binary file extensions.

## Alternatives

- In-process foreign function interface bindings (rejected)
  Rejected because: Increases maintenance overhead, introduces runtime ABI constraints, and departs from standard command-line interface execution models.
  When valid: When microsecond invocation latency and direct in-memory object exchange are required.
- Hardcoded static filesystem executable paths (rejected)
  Rejected because: Fails across disparate operating systems, non-standard directory layouts, and virtual runtime prefixes.
  When valid: When running within an immutable single-target deployment environment with predetermined file layouts.

## Risks

- Executable binary is missing or inaccessible in non-standard execution environments.
  Mitigation: Ensure find_ruff_bin handles missing targets by raising RuffNotFound and terminating with a non-zero exit status.
  Owner: Engineering team
- Argument vector modification or injection during process delegation.
  Mitigation: Pass argument arrays directly to subprocess runners without intermediate shell interpretation.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Locate target executable binaries dynamically through runtime configuration inspection and platform-appropriate executable extension matching.
- Forward argument arrays directly to process invocation protocols without shell interpolation.

## Continuation Context

Verify commands:

- Discover the project test runner and execute integration tests verifying binary location resolution and dispatch behavior.
- Discover and run the project verification suite validating return code and argument vector propagation.

Accept when:

- Binary discovery successfully locates the executable or raises RuffNotFound when missing.
- Command-line arguments and process termination return codes are propagated without alteration.

## Enforcement

- Verified by: Automated test suites executing mock and integration subprocess dispatch checks.
- Verified by: Continuous integration validation of exit status propagation.
- Verified by: Peer review of entrypoint wrappers and execution contracts.
- Violation handling: Pull requests bypassing find_ruff_bin or altering subprocess return codes are blocked from merging.
- Exception process: Any deviation from dynamic resolution or subprocess forwarding requires submission and approval of an architectural exception.
