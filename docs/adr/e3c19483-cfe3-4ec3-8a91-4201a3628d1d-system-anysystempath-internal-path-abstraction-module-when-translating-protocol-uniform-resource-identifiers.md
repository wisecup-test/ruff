---
version: 2
name: e3c19483-cfe3-4ec3-8a91-4201a3628d1d-system-anysystempath-internal-path-abstraction-module-when-translating-protocol-uniform-resource-identifiers
description: "system::AnySystemPath Internal Path Abstraction Module: When Translating Protocol Uniform Resource Identifiers"
metadata:
  actual:
    adr_id: e3c19483-cfe3-4ec3-8a91-4201a3628d1d
    status: accepted
    candidate_group_id: 6007e4a0-2845-4192-8f5b-8e8f8079b437
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# system::AnySystemPath Internal Path Abstraction Module: When Translating Protocol Uniform Resource Identifiers

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/**`

## Context

- Language server components must reconcile external protocol uniform resource identifiers with host filesystem paths during document tracking and notification processing.
- File change events received from client watchers require normalization into internal keys to synchronize in-memory document state with filesystem modifications.
- Certain protocol resource identifiers represent opaque resources that do not correspond directly to valid host filesystem paths and require defensive fallback handling.

## Problem Statement

Language server implementations must bridge external protocol uniform resource identifiers with host filesystem paths across document mutation, indexing, and notification handling. Relying on raw platform-specific path primitives or ad-hoc transformations introduces platform discrepancies, fragile path normalization, and failures when encountering non-standard or opaque resource identifiers.

## Decision

- **R-E3C19483-001** MUST: When translating protocol uniform resource identifiers to filesystem paths, components MUST validate the conversion through AnySystemPath and preserve fallback handling for opaque uniform resource identifiers when the identifier cannot resolve to a valid system path.

## Policy Block

In scope:

- Document management and in-memory representation components.
- Filesystem event and watched-file notification handling routines.
- Protocol uniform resource identifier to internal filesystem path conversion boundaries.

Out of scope:

- Pure in-memory virtual documents that have no representation or mapping on the host filesystem.
- External transport serialization layers that operate strictly on protocol-defined text payloads.

## Rationale

- The codebase consistently routes document paths and notification events through AnySystemPath, establishing a single contract for filesystem path semantics.
- Explicit path abstraction enables graceful fallback for opaque uniform resource identifiers while maintaining strict filesystem path validation for local files.
- Centralizing path representation prevents divergent path normalization logic between document management and file watching subsystems.

## Consequences

Positive:

- Unified and consistent filesystem path semantics across all document tracking and notification handling components.
- Predictable handling of opaque protocol uniform resource identifiers without corrupting document state or terminating server processes.
- Decoupled domain document storage from platform-specific path formatting differences.

Negative:

- Developers must convert between protocol uniform resource identifiers and AnySystemPath rather than using native path primitives directly.
- An additional indirection layer in document resolution requires defensive handling when paths cannot be mapped to the host filesystem.

## Alternatives

- Direct platform-native path string representations (rejected)
  Rejected because: Exposing raw platform path strings causes cross-platform divergence, complicates protocol uniform resource identifier mapping, and fails to accommodate opaque resource identifiers.
  When valid: Small standalone utilities without protocol uniform resource identifier interactions or cross-platform compatibility requirements.
- Standard library filesystem path primitives without domain wrappers (rejected)
  Rejected because: Standard library path primitives do not encapsulate protocol uniform resource identifier translation semantics or opaque resource handling required by server document workflows.
  When valid: Isolated components performing basic local filesystem queries independent of protocol notification handling.

## Risks

- Overhead of path validation and uniform resource identifier translation on high-frequency file event notifications.
  Mitigation: Cache resolved document keys and minimize repeated uniform resource identifier parsing during bulk change notifications.
  Owner: engineering team
- Improper handling of opaque non-file uniform resource identifiers leading to document key resolution mismatches.
  Mitigation: Enforce explicit fallback logging and dedicated opaque resource identifier pathways in document resolution test suites.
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
- Translate incoming protocol uniform resource identifiers into AnySystemPath instances at the system boundary before passing document references to internal stores.
- Retain explicit warning logs and fallback paths when protocol uniform resource identifiers cannot be converted to valid host filesystem paths.

## Continuation Context

Verify commands:

- Discover and execute the project primary test runner to ensure all document path normalization and file event notification suites pass.
- Discover and run the workspace static analysis and linting verification commands to validate compliance with internal path abstraction boundaries.

Accept when:

- All automated test suites verifying document resolution, path conversion, and watched file change notifications execute successfully.
- No static analysis violations or direct raw filesystem path manipulations are detected within document and notification modules.

## Enforcement

- Verified by: Automated test suite execution covering document path conversion and notification handling.
- Verified by: Static analysis and code review checks verifying that document keys and path operations use the AnySystemPath module.
- Violation handling: Pull requests introducing raw path strings or unvalidated uniform resource identifier operations are rejected at code review.
- Violation handling: Static analysis failures block continuous integration merges until path operations conform to the AnySystemPath abstraction.
- Exception process: Submit an architectural exception request detailing why the component cannot utilize AnySystemPath.
- Exception process: Obtain approval from the core server maintainers before introducing alternative path representation primitives.
