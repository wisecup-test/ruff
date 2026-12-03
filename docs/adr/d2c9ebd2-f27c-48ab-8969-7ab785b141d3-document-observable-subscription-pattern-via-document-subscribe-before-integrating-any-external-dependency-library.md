---
version: 2
name: d2c9ebd2-f27c-48ab-8969-7ab785b141d3-document-observable-subscription-pattern-via-document-subscribe-before-integrating-any-external-dependency-library
description: "Document Observable Subscription Pattern via document$.subscribe: Before Integrating Any External Dependency Library"
metadata:
  actual:
    adr_id: d2c9ebd2-f27c-48ab-8969-7ab785b141d3
    status: accepted
    candidate_group_id: 52929cad-fd81-4e31-a4ee-dbb30edc314f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - docs/js/**
---

# Document Observable Subscription Pattern via document$.subscribe: Before Integrating Any External Dependency Library

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `docs/js/**`

## Context

- The codebase contains a client-side integration utilizing document$.subscribe to invoke callback routines upon document lifecycle stream updates.
- The pattern is detected in a single script context rather than across multiple application modules or service boundaries.
- The pattern was flagged under message queue boundaries despite functioning as an in-browser observable event subscription.

## Problem Statement

Dynamic document transitions and page content updates require re-executing client-side setup functions such as text copying handlers without hard-coding direct DOM mutation observers across multiple scripts.

## Decision

- **R-D2C9EBD2-001** MUST: Before integrating any external dependency or library supporting observable subscriptions, developers MUST inspect the repository lock artifact to determine and verify the exact resolved dependency version against official documentation.

## Policy Block

In scope:

- Client-side document extension scripts requiring event hooks on page transitions.

Out of scope:

- Server-side integration boundaries, asynchronous backend message brokers, and inter-service communication channels.

## Rationale

- Subscribing to document$ provides a consolidated hook for page navigation events in client documentation.
- Restricting observable subscriptions to idempotent initialization handlers prevents duplicate event handlers upon repeated emissions.
- Evidence indicates single-file usage in documentation scripts, which does not constitute an enterprise-wide integration boundary.

## Consequences

Positive:

- Ensures client-side initialization routines execute consistently after document transition events.
- Decouples feature initialization callbacks from manual DOM readiness checks.

Negative:

- Introduces implicit dependency on the presence and timing of the global document$ observable stream.
- Risk of subtle memory leaks or repeated executions if subscriber callbacks are not idempotent.

## Alternatives

- Direct DOMContentLoaded or MutationObserver event listeners (rejected)
  Rejected because: Native DOMContentLoaded listeners do not fire on dynamic client-side route transitions without manual monkey-patching.
  When valid: Valid when documentation is rendered strictly as static HTML pages without single-page application navigation.
- Asynchronous background message queue integration (rejected)
  Rejected because: The detected pattern is a localized DOM observable subscription and does not warrant distributed queue infrastructure.
  When valid: Valid when publishing asynchronous events across decoupled backend services.

## Risks

- Callbacks subscribed to document$ may execute multiple times per session, creating duplicate event bindings.
  Mitigation: Ensure initialization routines clean up existing state or guard execution idempotently.
  Owner: engineering team
- The global document$ observable may fail to initialize if required runtime scripts do not load in order.
  Mitigation: Validate runtime existence of document$ or provide defensive fallbacks before subscribing.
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
- Verify that functions passed to document$.subscribe, such as setCopyText, are scoped and do not leak mutable global state.
- Confirm that client-side observable subscriptions remain isolated from backend message streaming workflows.

## Continuation Context

Verify commands:

- Discover and run the project's client-side linter and test suite to verify script syntax and adherence to subscription conventions.
- Execute the repository's documentation build and verification script to ensure client-side enhancements load without runtime console errors.

Accept when:

- The documentation build pipeline completes with zero script errors or unresolved references.
- Dynamic document transitions trigger subscribed setup handlers without duplicate execution.

## Enforcement

- Verified by: Automated static analysis checks during repository integration pipelines.
- Verified by: Peer review during code changes affecting client-side documentation scripts.
- Violation handling: Flag non-compliant global event listener attachments during review and require adherence to document$.subscribe.
- Violation handling: Block integration when external dependencies are referenced without lock-file version verification.
- Exception process: Submit an architectural review request outlining why direct DOM event hooks or alternative lifecycle methods are required.
