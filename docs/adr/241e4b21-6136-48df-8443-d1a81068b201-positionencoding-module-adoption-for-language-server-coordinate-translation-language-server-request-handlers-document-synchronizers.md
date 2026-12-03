---
version: 2
name: 241e4b21-6136-48df-8443-d1a81068b201-positionencoding-module-adoption-for-language-server-coordinate-translation-language-server-request-handlers-document-synchronizers
description: "PositionEncoding Module Adoption for Language Server Coordinate Translation: Language Server Request Handlers Document Synchronizers"
metadata:
  actual:
    adr_id: 241e4b21-6136-48df-8443-d1a81068b201
    status: accepted
    candidate_group_id: 5165c80a-4d8f-4fb1-b3bf-21ac0c1f10e7
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/**
---

# PositionEncoding Module Adoption for Language Server Coordinate Translation: Language Server Request Handlers Document Synchronizers

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/**`

## Context

- Language server protocol clients negotiate character offset encodings during session initialization to reconcile differences in string indexing models.
- Internal compiler and database components represent document spans using byte-based text sizes, whereas editor clients submit positions defined by line and character offsets.
- Discrepancies between client character encodings and internal byte offsets cause position drift, corrupted document synchronization, and misplaced language feature responses.
- Centralized position translation is required across server initialization, document synchronization, and language query dispatch.

## Problem Statement

Language server implementations must interoperate with diverse editor clients that calculate line and character positions using different character encoding models. Without a unified, server-wide position encoding abstraction, individual request handlers and document synchronization routines risk applying conflicting offset conversion strategies, resulting in corrupted document buffers, misaligned syntax highlights, and incorrect source navigation targets.

## Decision

- **R-241E4B21-001** MUST: All language server request handlers, document synchronizers, and protocol conversion utilities MUST utilize the internal PositionEncoding module as the authoritative abstraction for translating client character positions into internal text offsets.

## Policy Block

In scope:

- Language server protocol request handlers and response builders that translate between protocol positions and database text offsets.
- Document management routines and text change application handlers that synchronize buffer contents with client edits.
- Capability negotiation workflows executed during language server session initialization.

Out of scope:

- Internal syntax parsing and compiler database passes that operate strictly on internal text sizes without protocol interaction.
- Standalone batch utilities and command-line interfaces that do not establish a language server protocol connection.

## Rationale

- Centralizing position encoding representation in PositionEncoding guarantees that all protocol request handlers apply identical character-to-byte calculation rules.
- Passing PositionEncoding explicitly into document mutation methods ensures incremental edits maintain accurate line indices across multi-byte characters.
- Coupling position encoding with session snapshots and database query interfaces decouples protocol-level translation from core abstract syntax tree and index storage.

## Consequences

Positive:

- Eliminates character indexing divergence between editor clients and internal database text ranges across all supported protocol features.
- Ensures safe and reproducible document synchronization during rapid partial buffer edits.
- Provides a centralized integration point for capability negotiation and encoding-aware location conversions.

Negative:

- Requires passing position encoding contextual information across server request handlers and document modification boundaries.
- Introduces coordinate conversion overhead between protocol line-character positions and internal text offsets on every document interaction.

## Alternatives

- Hardcode a uniform character indexing model across all protocol conversion routines without runtime negotiation (rejected)
  Rejected because: Clients utilizing alternative character encodings experience offset misalignment and corrupted text synchronization.
  When valid: Valid only in single-client environments with strict and unalterable client protocol guarantees.
- Perform ad-hoc offset translations directly within individual request handlers without a centralized encoding type (rejected)
  Rejected because: Spreads offset calculation logic across handlers, leading to duplicated translation bugs and inconsistent range mappings.
  When valid: Valid only in minimal prototyping tools with a single document request handler.

## Risks

- Failure to propagate negotiated position encoding from server handshake results in default fallback divergence.
  Mitigation: Validate client capabilities during initialization and store resolved encoding on active session state.
  Owner: Language Server Engineering Team
- Performance degradation during high-frequency incremental edits over large documents with extensive multi-byte sequences.
  Mitigation: Use line index caching alongside position encoding to optimize offset translation during high-frequency edits.
  Owner: Language Server Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure all document modification pipelines invoke range translation helpers using the active position encoding before updating internal text buffers.
- Extract client position encoding capabilities during initialization handshake and store them within the session snapshot shared across request threads.

## Continuation Context

Verify commands:

- Execute the repository test suite via the build tool discovered from repository configuration to confirm position encoding translations pass all unit and integration checks.
- Run repository linter and static verification checks discovered from project metadata to ensure no direct raw offset calculations bypass the position encoding abstraction.

Accept when:

- All text document synchronization and incremental change test cases pass without offset drift across supported encodings.
- Language feature handlers accurately translate protocol locations to internal database file ranges under all negotiated encoding modes.

## Enforcement

- Verified by: Continuous integration test suites executing position conversion test scenarios across supported encodings.
- Verified by: Peer code review verifying all new protocol request handlers consume position encoding from active session state.
- Violation handling: Rejection of pull requests introducing manual character offset arithmetic or bypassing the centralized encoding abstraction.
- Violation handling: Build failure if text synchronization tests detect offset mismatches during document change application.
- Exception process: Submit an architectural exception request to the language server maintainers demonstrating why an isolated component must operate without coordinate translation awareness.
