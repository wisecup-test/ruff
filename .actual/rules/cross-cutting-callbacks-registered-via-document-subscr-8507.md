---
version: 2
name: cross-cutting-callbacks-registered-via-document-subscr-8507
description: "Document Observable Subscription Pattern via document$.subscribe: Callbacks Registered Via Document Subscribe Remain"
metadata:
  actual:
    adr_id: 8507ea70-a35a-43e7-b96b-b3ed6b600fc6
    status: accepted
    candidate_group_id: 52929cad-fd81-4e31-a4ee-dbb30edc314f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - docs/js/**
---

# Document Observable Subscription Pattern via document$.subscribe: Callbacks Registered Via Document Subscribe Remain

Scope: applies to `docs/js/**`.

These rules are ALWAYS ACTIVE for:
- Client-side document extension scripts requiring event hooks on page transitions.

### Rules

- **R-8507EA70-001** SHOULD: Callbacks registered via document$.subscribe SHOULD remain idempotent to prevent side-effect accumulation across repeated stream emissions.

### Verify

- Discover and run the project's client-side linter and test suite to verify script syntax and adherence to subscription conventions.
- Execute the repository's documentation build and verification script to ensure client-side enhancements load without runtime console errors.

**Accept when:**

- The documentation build pipeline completes with zero script errors or unresolved references.
- Dynamic document transitions trigger subscribed setup handlers without duplicate execution.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks during repository integration pipelines.
- Verified by: Peer review during code changes affecting client-side documentation scripts.
- Violation handling: Flag non-compliant global event listener attachments during review and require adherence to document$.subscribe.
- Violation handling: Block integration when external dependencies are referenced without lock-file version verification.
- Exception process: Submit an architectural review request outlining why direct DOM event hooks or alternative lifecycle methods are required.
</enforcement>
