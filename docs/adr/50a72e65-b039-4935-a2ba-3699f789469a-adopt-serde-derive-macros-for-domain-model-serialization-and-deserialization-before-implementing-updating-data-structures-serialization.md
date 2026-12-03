---
version: 2
name: 50a72e65-b039-4935-a2ba-3699f789469a-adopt-serde-derive-macros-for-domain-model-serialization-and-deserialization-before-implementing-updating-data-structures-serialization
description: "Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Before Implementing Updating Data Structures Serialization"
metadata:
  actual:
    adr_id: 50a72e65-b039-4935-a2ba-3699f789469a
    status: accepted
    candidate_group_id: 4e7f06db-5ac7-4e24-992d-1a7984f2910f
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adopt Serde Derive Macros for Domain Model Serialization and Deserialization: Before Implementing Updating Data Structures Serialization

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Domain models, configuration options, rule definitions, and report emitter payloads require bidirectional conversion between in-memory representations and serialized data formats.
- Manual implementation of serialization and deserialization routines introduces boilerplate, increases human error risk during schema evolution, and lacks consistency across modules.
- The codebase relies on declarative procedural derive macros to generate serialization logic directly from struct and enum declarations.

## Problem Statement

Internal domain types and configuration structures must be serialized for diagnostic emission, rule resolution, caching, and external interchange without maintaining manual parsing and formatting logic. Inconsistent or manual serialization implementations lead to maintenance overhead, schema divergence, and potential runtime deserialization failures.

## Decision

- **R-50A72E65-001** MUST: Before implementing or updating data structures using the serialization framework, the consumer MUST inspect the repository lock artifact to determine the exact resolved version and verify that all invoked derive macros and attributes conform to that release.

## Policy Block

In scope:

- Domain entities, configuration settings, rule selectors, and structured output payloads that are transferred across process boundaries or persisted to storage.

Out of scope:

- Transient internal state, scratch buffers, and opaque references that are never serialized, persisted, or exported.

Exceptions:

- **EXC-29-001** A third-party foreign type does not support derive macros and requires a custom remote serialization adapter.
  Approval: Architecture Lead Review
  Documentation: Document the foreign type constraint and adapter implementation in module comments.

## Rationale

- Automated derive macros ensure that serialization routines remain synchronized with structural changes in structs and enums at compile time.
- Standardizing on declarative macro generation eliminates repetitive parsing boilerplate and reduces formatting errors.
- Unit and snapshot tests substantiate that derived serialization schemas reliably validate against structured interchange formats.

## Consequences

Positive:

- Establishes uniform serialization contracts across domain structures, configuration settings, and diagnostic emitters.
- Eliminates repetitive manual serialization boilerplate and reduces schema synchronization defects.
- Provides compile-time verification of field-level serialization compatibility.

Negative:

- Macro expansion introduces incremental overhead to compilation cycles.
- Structural modifications to internal struct fields alter serialized schemas unless explicitly annotated with naming attributes.

## Alternatives

- Manual trait implementation for all serialization routines (rejected)
  Rejected because: Manual trait implementations incur substantial boilerplate, risk field omission during struct refactoring, and introduce unnecessary maintenance overhead.
  When valid: Valid only when non-standard bit-level streaming or complex stateful serialization cannot be expressed through derive attributes.
- Ad-hoc string formatting and hand-rolled parsers (rejected)
  Rejected because: Ad-hoc formatting lacks schema validation, is susceptible to malformed output errors, and fails to provide structured error handling.
  When valid: Valid only for trivial single-value debug representation.

## Risks

- Accidental schema breaking changes due to field renaming or structural reorganization without explicit serialization attribute pinning.
  Mitigation: Enforce snapshot testing and automated serialization contract validation across structured output formats.
  Owner: engineering team
- Increased compilation time resulting from heavy procedural macro expansion across large numbers of domain types.
  Mitigation: Isolate derived models within dedicated modules and restrict derive attributes to required traits.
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
- Ensure structs and enums intended for external transfer derive Serialize and, when configuration ingestion is required, Deserialize.
- Validate serialized output structures against baseline snapshots to prevent unintended schema shifts during refactoring.

## Continuation Context

Verify commands:

- Discover and run the project test suite using the project build system to verify that all serialized data models pass unit and snapshot validations.
- Discover and execute the compiler check command defined in the project build configuration to ensure procedural derive macros expand without errors.

Accept when:

- All domain structures requiring serialization successfully compile with derived trait implementations.
- Test suites validating serialization output and snapshot consistency execute with zero failures.

## Enforcement

- Verified by: Automated continuous integration testing pipelines that execute build checks and test suites on all pull requests.
- Verified by: Peer code review ensuring declarative derive attributes are consistently applied to data models.
- Violation handling: Continuous integration builds fail when manual trait implementations or malformed serialization derives are introduced.
- Violation handling: Pull requests violating serialization standards are blocked until converted to declarative macro patterns.
- Exception process: Teams submit an exception request detailing why custom serialization is strictly required, requiring architecture lead approval.
