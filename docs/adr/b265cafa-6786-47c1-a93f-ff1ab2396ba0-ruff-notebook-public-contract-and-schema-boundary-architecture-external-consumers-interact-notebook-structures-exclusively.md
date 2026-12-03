---
version: 2
name: b265cafa-6786-47c1-a93f-ff1ab2396ba0-ruff-notebook-public-contract-and-schema-boundary-architecture-external-consumers-interact-notebook-structures-exclusively
description: "ruff_notebook Public Contract and Schema Boundary Architecture: External Consumers Interact Notebook Structures Exclusively"
metadata:
  actual:
    adr_id: b265cafa-6786-47c1-a93f-ff1ab2396ba0
    status: accepted
    candidate_group_id: efb3f774-cc3e-4d1d-9543-924ee21d6b04
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# ruff_notebook Public Contract and Schema Boundary Architecture: External Consumers Interact Notebook Structures Exclusively

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_notebook`

Applies to:
- `src/**`

## Context

- The codebase requires structured parsing, indexing, and bidirectional conversion of notebook documents across multiple processing stages.
- Direct manipulation of unstructured notebook payloads creates fragmentation, schema discrepancies, and coordinate misalignment across analysis routines.
- A dedicated module contract encapsulates raw serialization entities, cell boundaries, and line-column translation to present a unified external interface.
- External callers require guaranteed round-trip serialization fidelity alongside deterministic cell position mapping without exposing internal coordinate storage.

## Problem Statement

Consumers interacting with notebook documents require a cohesive, type-safe public contract that isolates raw serialization structures from cell extraction and source coordinate translation, preventing coordinate divergence and schema instability during document analysis.

## Decision

- **R-B265CAFA-001** MUST: External consumers MUST interact with notebook structures exclusively through the designated public contracts of the ruff_notebook module rather than parsing raw document structures directly.

## Policy Block

In scope:

- All modules and components that parse, validate, index, or serialize notebook documents.
- Public interfaces consuming or producing structured notebook cells and text coordinate indices.

Out of scope:

- Internal implementations that operate exclusively on standalone non-notebook source text buffers.
- Low-level byte-oriented transport utilities that do not parse notebook document structures.

## Rationale

- Establishing rigid public contracts around notebook schemas isolates downstream analysis components from changes in underlying document serialization specifications.
- Encapsulating line and column coordinate translation inside index structures eliminates coordinate drift between multi-cell notebook representations and single-source representations.
- Enforcing derived serialization and round-trip verification guarantees that notebook modifications preserve formatting and metadata across write operations.

## Consequences

Positive:

- Guarantees schema consistency across all document ingestion and formatting workflows.
- Prevents coordinate calculation errors by centralizing cell boundary and line translation logic.
- Enforces deterministic round-trip serialization with structural preservation of metadata.

Negative:

- Introduces memory overhead by retaining both raw document structures and indexed cell source buffers during processing.
- Requires ongoing maintenance of public contracts whenever external notebook specification formats evolve.

## Alternatives

- Directly expose untyped generic value trees for notebook processing without dedicated schema contracts (rejected)
  Rejected because: Lacks compile-time schema validation and risks coordinate calculation drift across disparate consumers.
  When valid: Only suitable for generic inspection utilities that perform zero cell coordinate mapping or syntax transformations.
- Embed notebook cell extraction and coordinate tracking directly within general linter and formatter modules (rejected)
  Rejected because: Violates boundary isolation and duplicates complex indexing logic across independent consumers.
  When valid: Acceptable only in single-purpose prototypes where notebook support is never shared across components.

## Risks

- Coordinate divergence if cell offset indexing becomes unsynchronized with transformed source text.
  Mitigation: Expose transactional update methods that recalculate cell offsets and row indices alongside source modifications.
  Owner: engineering team
- Serialization schema incompatibility when processing notebook documents created under alternative specification versions.
  Mitigation: Derive flexible deserialization patterns and validate round-trip invariants with comprehensive contract test suites.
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
- Construct notebook representations using validated factory constructors to ensure both source buffers and index tables initialize in a synchronized state.
- Implement round-trip equality testing on all public contracts to verify that serialization preserves document integrity.

## Continuation Context

Verify commands:

- find . -maxdepth 3 -type f -exec grep -l "NotebookIndex" {} +
- find . -maxdepth 3 -type f -exec grep -l "from_raw_notebook" {} +
- find . -maxdepth 3 -type f -exec grep -l "RawNotebook" {} +

Accept when:

- Verification discovery locates public contract definitions and all associated unit and round-trip test suites succeed.
- Public interfaces for notebook parsing and coordinate translation maintain bidirectional mapping consistency without regressions.

## Enforcement

- Verified by: Automated continuous integration executing workspace test suites and contract verification passes.
- Verified by: Code review validating adherence to public module boundaries and encapsulation rules.
- Violation handling: Pull requests exposing raw internal structures or circumventing public contract boundaries are blocked from merging.
- Violation handling: Violations discovered in downstream modules require refactoring to use authorized public API methods.
- Exception process: Exceptions require approval from project architecture maintainers documented via architectural review records.
