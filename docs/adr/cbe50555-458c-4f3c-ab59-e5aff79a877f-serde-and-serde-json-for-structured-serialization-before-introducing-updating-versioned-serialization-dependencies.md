---
version: 2
name: cbe50555-458c-4f3c-ab59-e5aff79a877f-serde-and-serde-json-for-structured-serialization-before-introducing-updating-versioned-serialization-dependencies
description: "Serde and Serde JSON for Structured Serialization: Before Introducing Updating Versioned Serialization Dependencies"
metadata:
  actual:
    adr_id: cbe50555-458c-4f3c-ab59-e5aff79a877f
    status: accepted
    candidate_group_id: 2e8878bd-ada1-43a2-b5bd-bd726ed351ee
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Serde and Serde JSON for Structured Serialization: Before Introducing Updating Versioned Serialization Dependencies

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_notebook`

Applies to:
- `src/**`

## Context

- Notebook processing modules require parsing, validating, and mutating structured document formats containing multiple cell types, metadata, and execution artifacts.
- In-memory representations must support lossless round-trip transformations between serialized document strings and typed domain structures.
- Raw serialization failures must be translated into explicit domain error classifications to provide clear diagnostic feedback to callers.

## Problem Statement

Ingesting and manipulating structured document formats without standardized serialization frameworks leads to fragile parsing logic, untyped error handling, and inconsistent round-trip data transformations across notebook analysis workflows.

## Decision

- **R-CBE50555-001** MUST: Before introducing or updating versioned serialization dependencies, consumers MUST inspect the project dependency lock artifact to determine and adhere to the exact resolved library version.

## Policy Block

In scope:

- Document parsing, cell extraction, and notebook serialization components handling structured document formats.

Out of scope:

- Low-level source code parsing and tokenization routines operating on unstructured raw text streams.

## Rationale

- Adopting Serde and Serde JSON ensures uniform, high-performance serialization backed by derive macro implementations.
- Structured error categorization enables callers to cleanly distinguish between invalid syntax and invalid schema payloads.
- Typed data models prevent schema drift and protect internal analysis pipelines from unexpected document payload shapes.

## Consequences

Positive:

- Enforces type safety and schema validation at document ingestion boundaries.
- Guarantees consistent round-trip fidelity between in-memory models and serialized document representations.
- Decouples external serialized syntax parsing from downstream static analysis and diagnostic mapping.

Negative:

- Domain models remain tightly bound to the serialization library ecosystem conventions and trait hierarchies.
- Schema changes necessitate corresponding updates to internal data structure definitions and error mapping layers.

## Alternatives

- Manual string manipulation and untyped key-value dictionary parsing (rejected)
  Rejected because: Increases error surface for malformed syntax and fails to provide compile-time guarantees for structured document schemas.
  When valid: Valid only when parsing unstructured text or environments where binary footprint prohibits external libraries.
- Ad hoc custom parser implementations for notebook JSON schema structures (rejected)
  Rejected because: Imposes substantial maintenance overhead and duplicates existing tested parser implementations.
  When valid: Valid when targeting non-standard proprietary document schemas incompatible with standard serialization formats.

## Risks

- Upstream document schema variations may trigger unexpected deserialization errors on non-standard document formats.
  Mitigation: Implement comprehensive round-trip test suites covering varied schema configurations and edge cases.
  Owner: engineering team
- Breaking changes in underlying serialization dependencies could impact parser compatibility across project workspaces.
  Mitigation: Audit library dependencies via lock artifacts and verify interface compatibility against locked versions prior to adoption.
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
- Construct public instantiation functions that accept filesystem paths, raw source buffers, and pre-parsed document objects.
- Ensure all derived serialization traits adhere to repository-wide convention for model derivations.

## Continuation Context

Verify commands:

- # Discover repository test execution harness and run unit test suites covering document serialization
- # Execute round-trip validation tests to confirm bidirectional serialization integrity

Accept when:

- All unit and round-trip tests covering document serialization and deserialization pass without regression.
- Schema parsing errors correctly map to designated domain error variants without exposing raw underlying parser errors.

## Enforcement

- Verified by: Automated continuous integration test suites executing document parsing and round-trip verification tests.
- Verified by: Static code analysis and peer review ensuring domain models implement required serialization traits.
- Violation handling: Pull requests introducing manual document parsing or bypassing domain error mappings are blocked from merging.
- Violation handling: Violations identified in code reviews must be refactored to use standard serialization abstractions.
- Exception process: Submit an architectural request with technical justification demonstrating why standard serialization abstractions cannot satisfy performance or format constraints.
- Exception process: Obtain approval from module maintainers before introducing alternative document parsing mechanisms.
