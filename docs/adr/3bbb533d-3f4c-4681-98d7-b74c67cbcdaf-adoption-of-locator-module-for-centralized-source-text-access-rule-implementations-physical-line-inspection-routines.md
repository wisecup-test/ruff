---
version: 2
name: 3bbb533d-3f4c-4681-98d7-b74c67cbcdaf-adoption-of-locator-module-for-centralized-source-text-access-rule-implementations-physical-line-inspection-routines
description: "Adoption of Locator Module for Centralized Source Text Access: Rule Implementations Physical Line Inspection Routines"
metadata:
  actual:
    adr_id: 3bbb533d-3f4c-4681-98d7-b74c67cbcdaf
    status: accepted
    candidate_group_id: 7925cc86-1d61-4677-bb14-4ad291f3f229
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adoption of Locator Module for Centralized Source Text Access: Rule Implementations Physical Line Inspection Routines

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_linter`

Applies to:
- `src/**`

## Context

- Linter rules and fix engines must inspect source text, token spans, and comment ranges across various syntax constructs.
- Independent calculation of line offsets and byte-to-character boundaries by individual rules risks inconsistent diagnostics and redundant computation.
- A centralized source representation is needed to provide uniform slicing, indexing, and coordinate retrieval across all rule implementations and fix transformations.

## Problem Statement

Without a centralized source text abstraction, individual lint rules and code-fix processors would duplicate source string memory or inconsistently compute coordinate mappings and slices, leading to runtime divergence, degraded performance, and maintenance overhead.

## Decision

- **R-3BBB533D-001** MUST: All rule implementations, physical line inspection routines, and diagnostic fix transformations MUST access underlying source text and character offset spans exclusively through the shared Locator abstraction.

## Policy Block

In scope:

- Rule checking implementations evaluating AST nodes, tokens, or comment ranges against source text
- Physical line checkers inspecting source code layout, line lengths, and whitespace
- Automated fix application routines modifying source text slices

Out of scope:

- Pure AST semantic checks that do not require raw text or byte range slicing
- CLI configuration parsing and orchestration routines operating prior to file ingestion

## Rationale

- The Locator abstraction provides a consistent, high-performance interface for obtaining source slices and token ranges across fifty-eight rule modules without duplicating file contents in memory.
- Centralizing coordinate and range lookups eliminates disparities between byte indices and character offsets across distinct rule plugins.
- Passing Locator instances by immutable reference enables deterministic fix generation and prevents redundant allocations during traversal.

## Consequences

Positive:

- Guarantees unified offset and slice calculations across all rule families and fix applicators.
- Minimizes memory overhead by sharing a single immutable source buffer reference across AST, token, and physical line passes.
- Simplifies unit testing of individual lint rules and fix transformations by allowing isolated Locator construction from string literals.

Negative:

- Creates a pervasive structural coupling where almost every rule checker and fix module depends directly on the Locator interface.
- Changes to internal coordinate indexing representations require synchronized updates across multiple consuming checker modules.

## Alternatives

- Direct String Buffer Passing (rejected)
  Rejected because: Passing raw string slices directly to rules forces each rule to recompute coordinate conversions, line starts, and offset bounds independently, causing code duplication and potential indexing divergence.
  When valid: Only in trivial standalone utilities that perform single-pass regex matches on isolated lines without coordinate diagnostics.
- Per-Rule File Ingestion (rejected)
  Rejected because: Permitting individual rules to read source paths directly creates severe I/O bottlenecks and prevents consistent memory sharing across linter phases.
  When valid: In decoupled multi-process toolchains where worker processes inspect single files without shared AST or token representations.

## Risks

- Interface evolution of Locator coordinate mapping functions may break a large volume of rule implementations simultaneously.
  Mitigation: Expose stable high-level text slicing and range query helper methods while keeping internal index layouts encapsulated.
  Owner: Core Infrastructure Team
- Incorrect range calculation or multi-byte slicing within Locator could cause panics or misaligned diagnostic fixes across dependent rules.
  Mitigation: Enforce comprehensive boundary condition test suites covering non-ASCII characters, empty files, and multi-byte unicode code points.
  Owner: Quality Assurance and Rule Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct Locator instances at the entry point of the linting pipeline and propagate immutable references down to individual rule checkers and fix engines.
- When writing tests for new rules, instantiate the Locator directly using string fixtures to validate diagnostic ranges and fix outputs in complete isolation.

## Continuation Context

Verify commands:

- Discover the project test runner invocation from the repository configuration and execute the unit test suite covering rule diagnostics and fix generation.
- Execute the repository static analysis and compilation check to verify that all consuming modules adhere to the Locator API contract.

Accept when:

- All unit and integration tests covering rule diagnostic reporting and automated fix application pass without assertion failures.
- Static verification confirms that all rule modules retrieve source slices and coordinate ranges via the Locator interface without raw buffer duplication.

## Enforcement

- Verified by: Automated continuous integration test suites validating diagnostic ranges and fix application across all test cases.
- Verified by: Peer code review ensuring new rules consume the shared Locator rather than implementing custom source indexing.
- Violation handling: Pull requests introducing direct source reading, independent buffer allocation, or bypassing Locator range mapping are rejected during review.
- Violation handling: Automated continuous integration failure on compilation or test regression.
- Exception process: Exceptions must be proposed via an architectural review issue demonstrating why raw access is required, accompanied by benchmarking and security analysis.
