---
version: 2
name: 482a8794-156d-4550-89c5-551f5f53d0ec-std-path-path-module-adoption-before-implementing-code-that-relies-versioned
description: "std::path::Path Module Adoption: Before Implementing Code That Relies Versioned"
metadata:
  actual:
    adr_id: 482a8794-156d-4550-89c5-551f5f53d0ec
    status: accepted
    candidate_group_id: f68e9f11-cefd-4ee4-9c04-076576763ea1
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# std::path::Path Module Adoption: Before Implementing Code That Relies Versioned

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Filesystem path references are processed across configuration resolution and entrypoint execution modules.
- The codebase employs standard library path types for inspecting filesystem extensions and file targets.
- Internal formatting abstractions and macro utilities appear isolated to individual module implementations.

## Problem Statement

Handling file paths across configuration parsing and entrypoint operations requires consistent cross-platform abstractions without introducing unnecessary external dependencies or unstructured string representations.

## Decision

- **R-482A8794-001** MUST: Before implementing code that relies on versioned library dependencies, the consumer MUST inspect the repository lock artifact to determine resolved versions in accordance with the lock-version grounding policy.

## Policy Block

In scope:

- Modules defining public contracts for filesystem path resolution and configuration options.
- Entrypoint modules coordinating input file traversal and path inspection.

Out of scope:

- Internal string parsing routines that operate strictly on in-memory buffers without filesystem semantics.

## Rationale

- Using std::path::Path establishes standardized cross-platform path manipulation semantics using standard library primitives.
- Passing borrowed path slices avoids unnecessary heap allocations during recurring configuration checks and extension inspections.

## Consequences

Positive:

- Standardizes path inspection interfaces across entrypoint and option parsing components.
- Eliminates external dependency overhead for basic filesystem path contracts.

Negative:

- Restricts path representations to platform-native encodings which may require conversion when interfacing with string-only APIs.
- Standard library path abstractions provide minimal domain-specific validation compared to dedicated typed path packages.

## Alternatives

- Raw string slices for filesystem path arguments (rejected)
  Rejected because: Raw strings lack cross-platform separator handling and platform-specific path semantics
  When valid: When operating in virtual environments lacking filesystem concepts
- Third-party typed path libraries (rejected)
  Rejected because: Adds external dependency footprint without necessity given standard library path support
  When valid: When strict UTF-8 path guarantees are required across all host platforms

## Risks

- Platform differences in path separator semantics during cross-platform execution
  Mitigation: Enforce standard path manipulation methods provided by std::path::Path rather than manual string slicing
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
- Derive all path handling from borrowed std::path::Path instances to avoid unnecessary allocations.
- Consult the project dependency manifest and lock artifact to confirm any ecosystem-specific path extensions before introducing external wrappers.

## Continuation Context

Verify commands:

- Discover and execute the project compilation checks to verify type adherence for all std::path::Path boundaries.
- Discover and run the project test suite to validate cross-platform path behavior.

Accept when:

- All path-handling public functions accept std::path::Path references.
- Automated compilation and test execution passes without type errors.

## Enforcement

- Verified by: Automated continuous integration build checks verifying type signatures.
- Verified by: Peer code review examining public API signatures for path parameter conventions.
- Violation handling: Build failures on type incompatibility.
- Violation handling: Pull request rejection requiring replacement of string path parameters with std::path::Path references.
- Exception process: Submit an architectural review request documenting why raw string representations are required for specific external API integrations.
