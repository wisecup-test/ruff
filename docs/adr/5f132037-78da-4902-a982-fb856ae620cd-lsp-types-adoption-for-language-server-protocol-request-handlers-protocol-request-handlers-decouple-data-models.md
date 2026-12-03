---
version: 2
name: 5f132037-78da-4902-a982-fb856ae620cd-lsp-types-adoption-for-language-server-protocol-request-handlers-protocol-request-handlers-decouple-data-models
description: "lsp_types Adoption for Language Server Protocol Request Handlers: Protocol Request Handlers Decouple Data Models"
metadata:
  actual:
    adr_id: 5f132037-78da-4902-a982-fb856ae620cd
    status: accepted
    candidate_group_id: 6076aeeb-62b7-4d6c-87b8-00e9bc1b28d4
    evidence:
      source: deep
  scope:
    root: crates/ty_server
    paths:
      - src/server/api/**
---

# lsp_types Adoption for Language Server Protocol Request Handlers: Protocol Request Handlers Decouple Data Models

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ty_server`

Applies to:
- `src/server/api/**`

## Context

- The language server implementation interacts with external client environments following the Language Server Protocol specification.
- Ad-hoc serialization structures across disparate endpoints risk schema drift and protocol compliance inconsistencies.
- Standardizing server endpoints on lsp_types provides strongly typed request and response specifications that define the protocol boundary.
- Server request handlers evaluate incoming queries against immutable session snapshots to ensure isolated execution across concurrent operations.

## Problem Statement

Language server endpoints that manually parse protocol structures or couple protocol transport schemas with internal compiler representation models risk structural drift from the protocol specification and complicate maintenance. The server architecture requires a unified, strongly typed protocol binding library to model incoming requests and outgoing responses across all language feature endpoints while isolating internal database models.

## Decision

- **R-5F132037-001** MUST: Protocol request handlers MUST decouple protocol data models from internal compiler structures by passing an immutable session snapshot to internal query handlers and converting internal query results into protocol response items via explicit conversion functions.

## Policy Block

In scope:

- Language server protocol request handler implementations and endpoint adapters.
- Data conversion utilities transforming internal query results into language server protocol response data.

Out of scope:

- Internal compiler database query execution and syntax analysis modules operating downstream of the session boundary.
- Low-level transport streaming and framing mechanisms that do not interpret protocol payload semantics.

## Rationale

- Adopting lsp_types across request handlers enforces standard protocol compliance at compile time, eliminating structural serialization errors.
- Decoupling protocol models from internal project database structures protects internal compiler refactoring from breaking public protocol contracts.
- Executing protocol queries against session snapshots guarantees thread safety and read-only consistency during concurrent client interactions.

## Consequences

Positive:

- Strong type checking guarantees conformance with language server protocol schemas across all implemented capabilities.
- Boundary isolation cleanly separates internal database entities from external wire formats.
- Concurrent request handlers read from stable session snapshots without acquiring mutating locks on compiler state.

Negative:

- Every incoming request and outgoing response requires bidirectional transformation between protocol structures and internal database representations.
- Upgrades to protocol specification types require synchronizing conversion adapters across all dependent endpoint handlers.

## Alternatives

- Manual protocol structure definition and custom serialization (rejected)
  Rejected because: Custom protocol models increase maintenance burden and introduce protocol specification drift across endpoints.
  When valid: Valid only when communicating over proprietary non-standard protocol extensions not covered by standard protocol specifications.
- Exposing internal compiler database structures directly over the wire (rejected)
  Rejected because: Exposing internal structures breaks encapsulation, couples client protocol versions to compiler internals, and leaks implementation details.
  When valid: Valid only in internal testing harnesses where protocol boundary separation is intentionally bypassed.

## Risks

- Protocol specification updates in upstream bindings may introduce breaking changes across endpoint signatures.
  Mitigation: Isolate protocol model consumption to dedicated request modules and maintain centralized conversion functions.
  Owner: Language Server Engineering Team
- Conversion overhead between internal database entities and protocol response models could add latency to symbol-intensive queries.
  Mitigation: Design conversion helpers to map and stream data efficiently without intermediate allocations.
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
- Endpoint modules should be organized by protocol capability domain, pairing incoming request types with dedicated response converters.
- Session snapshot instances must remain read-only throughout request handling to prevent race conditions during parallel client evaluations.

## Continuation Context

Verify commands:

- Discover the project build and test orchestration commands from repository documentation and execute the automated test suite for server API request endpoints.
- Execute the repository code validation and type checking routines to confirm type adherence against protocol model contracts.

Accept when:

- All protocol endpoint test suites execute successfully with zero serialization or type compatibility failures.
- Repository static analysis and type checking routines pass without errors across all request handler modules.

## Enforcement

- Verified by: Automated continuous integration pipelines validating static typing, protocol schema adherence, and unit test pass rates.
- Verified by: Peer code reviews verifying that request handlers ingest protocol types and delegate through session snapshots.
- Violation handling: Pull requests introducing ad-hoc protocol definitions or bypassing session snapshot isolation will be blocked until refactored.
- Exception process: Exceptions for proprietary or experimental protocol methods require formal architectural review and documented protocol schema justification.
