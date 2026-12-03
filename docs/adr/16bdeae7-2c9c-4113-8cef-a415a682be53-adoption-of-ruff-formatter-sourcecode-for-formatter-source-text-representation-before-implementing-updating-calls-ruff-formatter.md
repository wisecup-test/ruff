---
version: 2
name: 16bdeae7-2c9c-4113-8cef-a415a682be53-adoption-of-ruff-formatter-sourcecode-for-formatter-source-text-representation-before-implementing-updating-calls-ruff-formatter
description: "Adoption of ruff_formatter::SourceCode for Formatter Source Text Representation: Before Implementing Updating Calls Ruff Formatter"
metadata:
  actual:
    adr_id: 16bdeae7-2c9c-4113-8cef-a415a682be53
    status: accepted
    candidate_group_id: 70aba197-38aa-4842-943b-e002d3e2cf43
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_formatter::SourceCode for Formatter Source Text Representation: Before Implementing Updating Calls Ruff Formatter

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/**`

## Context

- Formatter components must map trivia, comments, and AST ranges accurately against input source text without index out-of-bounds or boundary misalignment issues.
- Comment collection and debug printing require consistent text range slicing from the original source buffer across distinct module boundaries.
- Both formatting execution entrypoints and comment debugging suites depend on a unified source representation to coordinate range queries and snapshot generation.

## Problem Statement

Formatting passes and comment correlation routines require consistent, safe text range slicing across syntax tree nodes and trivia comments. Slicing raw string buffers directly across multiple modules risks indexing panics, offset drift, and inconsistent diagnostic output. A standardized source representation is required to manage text ranges uniformly throughout formatting and comment processing.

## Decision

- **R-16BDEAE7-001** MUST: Before implementing or updating calls to ruff_formatter::SourceCode, the engineer MUST inspect the project lock artifact to resolve the exact locked version and verify API compatibility against authoritative documentation.

## Policy Block

In scope:

- Modules responsible for syntax tree formatting, comment collection, and comment debugging.
- Entrypoint interfaces executing format and debug printing operations.

Out of scope:

- Standalone lexers and tokenizers that operate prior to formatter source container construction.
- Independent utility crates operating strictly on generic character streams.

## Rationale

- Adopting ruff_formatter::SourceCode centralizes range-based slicing logic, ensuring all submodules access source text through a common interface.
- The container type natively integrates with comment debugging and snapshot facilities, enabling deterministic verification of trivia placement.
- Encapsulation of source text coordinates reduces duplication and prevents boundary errors across multi-pass formatting routines.

## Consequences

Positive:

- Guarantees uniform range-based slicing and offset calculations across comment extraction and AST formatting routines.
- Centralizes source coordinate management, preventing multi-byte boundary errors during comment text extraction.
- Provides standardized debug visualization support for syntax trees and comment associations.

Negative:

- Couples comment mapping, debugging, and formatting routines directly to the ruff_formatter::SourceCode container type.
- Requires instantiating and passing the SourceCode structure throughout call hierarchies rather than using standard primitive string references.

## Alternatives

- Direct primitive string slicing and raw string slice references across formatter submodules (rejected)
  Rejected because: Passing unmanaged string slices decouples text ranges from source-level invariants, increasing the risk of multi-byte slicing panics and inconsistent offset representations between AST nodes and comments.
  When valid: Acceptable only in isolated leaf utility functions operating on standalone string tokens with no associated range coordinates.
- Ad hoc tuple containers coupling raw strings with custom offset indices (rejected)
  Rejected because: Creates fragmented, incompatible source representations across disparate formatter passes and complicates comment mapping.
  When valid: Acceptable during early exploratory prototyping prior to crate boundary stabilization.

## Risks

- Repeated allocation or cloning of source text representations could increase memory overhead during formatting runs.
  Mitigation: Pass borrowed references of the container rather than cloning underlying source buffers.
  Owner: engineering team
- Breaking API changes in the source container module could disrupt downstream comment association passes.
  Mitigation: Adhere strictly to the lock-version grounding policy and verify source slice API contracts across version updates.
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
- Instantiate ruff_formatter::SourceCode once per formatting transaction and pass references down to AST visitor and comment association routines.
- Utilize the slice method on ruff_formatter::SourceCode alongside typed range abstractions to extract trivia text for comments and debug representations.

## Continuation Context

Verify commands:

- discover_project_test_runner && execute_test_suite
- discover_project_linter && execute_linter

Accept when:

- All unit and snapshot tests exercising comment formatting and SourceCode slicing execute cleanly without errors.
- Static analysis confirms all comment handling and CLI formatting components use ruff_formatter::SourceCode for source text operations without raw index slicing.

## Enforcement

- Verified by: Automated build and test suites executing comment mapping and formatting tests in continuous integration.
- Verified by: Peer code review checking that new formatting passes adhere to standard source abstraction APIs.
- Violation handling: Code reviews must block patches introducing raw string index slicing in comment or formatting pipelines.
- Violation handling: Violations flagged during automated checks must be refactored to consume ruff_formatter::SourceCode prior to merge.
- Exception process: Submit an architectural exception request detailing why the component cannot consume ruff_formatter::SourceCode.
- Exception process: Obtain sign-off from module maintainers before introducing alternative string container types.
