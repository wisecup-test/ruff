---
version: 2
name: c23ab9ca-f39c-4dbe-9dc2-b13e8798564e-ruff-db-source-source-text-query-interface-adoption-diagnostic-generation-protocol-feature-modules-derive
description: "ruff_db::source::source_text Query Interface Adoption: Diagnostic Generation Protocol Feature Modules Derive"
metadata:
  actual:
    adr_id: c23ab9ca-f39c-4dbe-9dc2-b13e8798564e
    status: accepted
    candidate_group_id: c70c2106-d087-4074-a8b5-462186e65aa0
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# ruff_db::source::source_text Query Interface Adoption: Diagnostic Generation Protocol Feature Modules Derive

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/**`

## Context

- Language server endpoints handle concurrent requests such as semantic tokens, folding ranges, and diagnostics that require access to the current source code of analyzed documents.
- Directly reading source files from the file system within individual request handlers introduces I/O bottlenecks and risks desynchronization with unsaved client buffers.
- The codebase standardizes on the `ruff_db` query interface to centralize incremental computation, caching, and document state management across server operations.

## Problem Statement

Language server handlers require efficient and consistent access to document source text across semantic token generation, folding range calculations, and diagnostic analysis. Directly accessing the file system or maintaining redundant in-memory string caches inside individual handlers leads to memory bloat, I/O latency, and data divergence between concurrent operations.

## Decision

- **R-C23AB9CA-001** MUST: Diagnostic generation and protocol feature modules MUST derive text ranges against the source text queried from `ruff_db::source::source_text` to maintain positional synchronization.

## Policy Block

In scope:

- All language server request handlers and API endpoints requiring document content access.
- Background diagnostic computation routines and syntax analysis workers.

Out of scope:

- Standalone CLI execution paths operating independently of the language server database runtime.
- Test harnesses explicitly designed to mock raw file system boundaries.

Exceptions:

- **EXC-20-001** Integration tests simulating external process boundaries that deliberately exercise file system synchronization.
  Approval: Server architecture maintainers
  Documentation: Documented inline with test rationale referencing the test harness requirements.

## Rationale

- Centralizing source text retrieval through `ruff_db::source::source_text` integrates server handlers with the database query memoization system.
- Utilizing the unified database source text query allows handlers to borrow source slices via `std::borrow::Cow` without heap reallocations.
- Uniform query patterns across semantic tokens, folding ranges, and diagnostics prevent divergence between client document states and server responses.

## Consequences

Positive:

- Guarantees consistent, synchronized document text access across all language server protocol feature endpoints.
- Enables incremental memoization and avoids redundant disk I/O and duplicate string allocations.
- Preserves zero-copy or borrowed string representations during tokenization, folding, and diagnostic evaluation.

Negative:

- Couples request handlers and diagnostic workers directly to the database query system and its transaction model.
- Requires passing the database context through all intermediate request processing call stacks.

## Alternatives

- Direct File System Reads in Request Handlers (rejected)
  Rejected because: Bypasses incremental compilation caches, causes file descriptor exhaustion, and risks reading stale or unsaved file states during active language server editing sessions.
  When valid: Standalone CLI utilities operating strictly on single files outside of an incremental database runtime.
- Handler-Local In-Memory Document Buffering (rejected)
  Rejected because: Duplicates document text in memory across multiple server handlers and risks desynchronization between concurrent request pipelines.
  When valid: Stateless single-request scripts that do not share a common project database context.

## Risks

- Database locking or contention under heavy concurrent language server request volume.
  Mitigation: Design request handlers to acquire short-lived database snapshots rather than holding locks across async boundaries.
  Owner: Server Architecture Team
- Upstream API churn in database query signatures breaking handler implementations.
  Mitigation: Encapsulate database query helpers within a narrow server API facade to isolate upstream signature adjustments.
  Owner: Server Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure that database snapshots or references passed to request handlers remain valid for the lifetime of AST inspection and text range computation.
- Leverage borrowed string references from the source text query to prevent unnecessary allocations when slicing text ranges.

## Continuation Context

Verify commands:

- Discover the workspace build and verification entrypoint from the repository manifest and execute the test suite covering server API handlers.
- Discover and run the workspace static analysis and linting checks to confirm compliance with query database source text access conventions.

Accept when:

- All language server request handler and diagnostic tests pass without regression.
- Static analysis confirms all source text access in server handlers routes through the database query interface without direct file reads.

## Enforcement

- Verified by: Automated architectural linting and dependency boundary checks in continuous integration.
- Verified by: Peer code review on all pull requests modifying server API handlers or document query logic.
- Violation handling: Pull requests introducing direct file I/O or bypassed text retrieval in server request handlers will be blocked by automated checks.
- Violation handling: Violations identified during code review must be refactored to use the standardized database source text query interface before merge.
- Exception process: Submit an architectural RFC outlining why the centralized database query interface cannot accommodate the specific document retrieval need.
- Exception process: Obtain written approval from server architecture maintainers before implementing alternative document retrieval mechanisms.
