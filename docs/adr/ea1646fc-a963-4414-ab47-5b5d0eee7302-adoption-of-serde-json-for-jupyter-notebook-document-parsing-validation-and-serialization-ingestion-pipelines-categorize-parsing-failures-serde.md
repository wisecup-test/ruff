---
version: 2
name: ea1646fc-a963-4414-ab47-5b5d0eee7302-adoption-of-serde-json-for-jupyter-notebook-document-parsing-validation-and-serialization-ingestion-pipelines-categorize-parsing-failures-serde
description: "Adoption of serde_json for Jupyter Notebook Document Parsing, Validation, and Serialization: Ingestion Pipelines Categorize Parsing Failures Serde"
metadata:
  actual:
    adr_id: ea1646fc-a963-4414-ab47-5b5d0eee7302
    status: accepted
    candidate_group_id: 80edaee6-f1aa-45f7-9b85-faf123454229
    evidence:
      source: deep
  scope:
    root: crates/ruff_notebook
    paths:
      - src/**
---

# Adoption of serde_json for Jupyter Notebook Document Parsing, Validation, and Serialization: Ingestion Pipelines Categorize Parsing Failures Serde

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_notebook`

Applies to:
- `src/**`

## Context

- Jupyter notebooks are structured JSON documents containing cell arrays, execution metadata, and language kernel specifications.
- Components operating on notebook source code require deterministic ingestion that converts serialized JSON into indexable cell models and validates schema correctness.
- Ingestion routines must distinguish between fundamental JSON syntax malformations and schema validation discrepancies to emit clear diagnostics.

## Problem Statement

Extracting, modifying, and round-tripping executable code inside notebook documents requires structured deserialization that validates JSON schemas, classifies syntax versus schema errors, and preserves text offsets without resorting to error-prone manual JSON parsing.

## Decision

- **R-EA1646FC-001** MUST: Ingestion pipelines MUST categorize parsing failures using serde_json::error::Category to distinguish low-level syntax errors from high-level schema violations.

## Policy Block

In scope:

- Modules handling notebook file reading, source code extraction, cell indexing, and document serialization.
- Domain models representing Jupyter notebook schemas and cell contents.

Out of scope:

- Core linting and abstract syntax tree analysis passes operating purely on extracted source strings.
- Command-line interface argument parsing and logging subsystems.

## Rationale

- Using serde_json provides compile-time verified serialization and deserialization across complex multi-format document structures.
- Explicit error categorization via serde_json::error::Category allows domain error types to cleanly distinguish invalid JSON syntax from schema mismatches.
- Derived serialization traits eliminate manual string assembly and ensure deterministic document round-trips.

## Consequences

Positive:

- Enforces compile-time type safety and structural validation across notebook document parsing and serialization boundaries.
- Provides systematic classification between syntax-level JSON errors and notebook-level schema invalidities.
- Guarantees deterministic round-trip serialization ensuring cell boundaries, source offsets, and line indices remain aligned.

Negative:

- Increases compilation time and binary footprint by incorporating serialization framework dependencies into the core crate.
- Requires domain schema definitions to be maintained and synchronized whenever notebook specification versions evolve.

## Alternatives

- Manual string extraction and regular expression parsing of notebook cells (rejected)
  Rejected because: Ad-hoc text parsing fails to adhere to complex JSON escaping rules and multi-line source arrays, resulting in frequent parsing failures and schema corruption.
  When valid: When parsing simple single-line markers in unformatted flat text files where full document parsing is unnecessary.
- Dynamic untyped JSON tree traversal (rejected)
  Rejected because: Untyped tree navigation postpones schema mismatch detection to runtime, resulting in brittle error handling and defensive traversal checks across consumers.
  When valid: When handling arbitrary external payloads whose structural schemas are completely unknown at compile time.

## Risks

- Strict schema deserialization may reject notebooks containing unrecognized third-party metadata extensions.
  Mitigation: Configure document structs or cell metadata fields with flexible container mapping to ignore or preserve unknown fields during deserialization.
  Owner: engineering team
- Parsing large multi-cell notebook JSON files in memory can incur heap allocation overhead.
  Mitigation: Stream or slice underlying source buffers when constructing index offsets rather than cloning cell source strings repeatedly.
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
- Model notebook schemas as strongly typed hierarchical data structures with derived serialization traits to guarantee strict compile-time schema conformance.
- Map deserialization errors systematically to domain error variants by inspecting parser error classifications to provide actionable diagnostics.

## Continuation Context

Verify commands:

- Discover the workspace test execution script from repository configuration and execute test suites targeting notebook parsing and serialization modules.
- Discover and run the project code verification and quality checks to confirm serialization contracts conform to workspace standards.

Accept when:

- All unit and integration tests for notebook parsing, cell extraction, and round-trip serialization pass without schema errors.
- Error mapping correctly differentiates malformed JSON payloads from schema validation failures across test fixtures.

## Enforcement

- Verified by: Automated unit and round-trip tests executed in continuous integration pipelines.
- Verified by: Architectural and peer code reviews for notebook ingestion and serialization paths.
- Violation handling: Pull requests attempting manual JSON string manipulation or unverified schema traversal will be blocked during review.
- Exception process: Exceptions require documented justification demonstrating why strongly typed serialization cannot represent the target data structure, reviewed and approved by the core engineering team.
