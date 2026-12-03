---
version: 2
name: f16cba17-0d75-43cd-9023-a4ba37d404d2-adoption-of-serde-serialize-for-data-model-serialization-before-implementing-consuming-serialization-dependencies-consumer
description: "Adoption of serde::Serialize for Data Model Serialization: Before Implementing Consuming Serialization Dependencies Consumer"
metadata:
  actual:
    adr_id: f16cba17-0d75-43cd-9023-a4ba37d404d2
    status: accepted
    candidate_group_id: 1ee36de9-76d1-46f6-a795-d9f58a9ade47
    evidence:
      source: deep
  scope:
    root: crates/ruff_ranged_value
    paths:
      - src/**
---

# Adoption of serde::Serialize for Data Model Serialization: Before Implementing Consuming Serialization Dependencies Consumer

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_ranged_value`

Applies to:
- `src/**`

## Context

- Structured domain models require serialization capabilities to support external configuration interchange and persistent representation.
- Wrapping data values with positional metadata structures allows preserving source context during data processing.
- Deriving serialization contracts declaratively reduces structural boilerplate across domain representations.

## Problem Statement

Data structures representing configuration and source-mapped entities require consistent serialization without repetitive manual encoding logic or loss of source location metadata.

## Decision

- **R-F16CBA17-001** MUST: Before implementing or consuming serialization dependencies, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify API compatibility against official documentation for that exact version.

## Policy Block

In scope:

- Domain structures representing configuration and positioned source data that require serialization.

Out of scope:

- Internal execution state objects and transient computational structures that do not participate in serialization.

## Rationale

- Deriving serde::Serialize establishes uniform serialization behavior across domain data structures while minimizing manual serialization boilerplate.
- Encapsulating positional data alongside domain values ensures source tracking is preserved without requiring disjoint tracking data structures.

## Consequences

Positive:

- Eliminates repetitive manual serialization code across structured data models.
- Guarantees structural consistency between declared fields and serialized representations.

Negative:

- Couples internal data model definitions directly to external serialization macro expansions.
- Increases compile-time macro expansion overhead during module build passes.

## Alternatives

- Manual trait implementation for data serialization (rejected)
  Rejected because: Manual implementation introduces repetitive encoding logic and increases maintenance overhead during schema evolution.
  When valid: Valid when wire representations diverge fundamentally from in-memory data structures.
- External schema mapping without derive macros (rejected)
  Rejected because: Separating serialization specifications from domain structures fragments data modeling contracts across disjoint modules.
  When valid: Valid when domain entities must maintain absolute isolation from external serialization dependencies.

## Risks

- Dependency drift between serialization macros and domain definitions could introduce breaking interface changes.
  Mitigation: Adhere to mandatory lock-version grounding to verify API compatibility against the exact locked dependency version.
  Owner: Engineering Team
- Accidental exposure of internal positional metadata structures to external serialization consumers.
  Mitigation: Provide explicit accessor contracts to decouple inner domain values from positional wrapper structures.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Apply derive macros directly to struct definitions to establish declarative serialization contracts.
- Provide public accessor methods on wrapper types to expose inner domain values independently from positional metadata.

## Continuation Context

Verify commands:

- Discover the project manifest and execute standard static analysis and test validation suites defined by the project configuration.
- Discover and run the project compilation verification to confirm all derive macro expansions compile without warnings.

Accept when:

- All data models deriving serialization traits compile cleanly under project validation checks.
- Automated test suites verify that serialized data outputs conform to expected schema specifications.

## Enforcement

- Verified by: Continuous integration pipelines executing compilation and automated validation suites.
- Verified by: Code review verification ensuring consistent adoption of declarative derive attributes on serializable models.
- Violation handling: Code contributions containing manual serialization implementations without documented exceptions are rejected in review.
- Exception process: Exceptions require architectural review approval when wire protocols require custom formatting incompatible with standard derive macros.
