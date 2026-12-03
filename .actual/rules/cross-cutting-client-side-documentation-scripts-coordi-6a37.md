---
version: 2
name: cross-cutting-client-side-documentation-scripts-coordi-6a37
description: "Document Observable Subscription Pattern via document$.subscribe: Client Side Documentation Scripts Coordinating Dynamic"
metadata:
  actual:
    adr_id: 6a370c45-4f8f-4df1-8c16-b0b83dc34d1f
    status: accepted
    candidate_group_id: 52929cad-fd81-4e31-a4ee-dbb30edc314f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - docs/js/**
---

# Document Observable Subscription Pattern via document$.subscribe: Client Side Documentation Scripts Coordinating Dynamic

Scope: applies to `docs/js/**`.

These rules are ALWAYS ACTIVE for:
- Client-side document extension scripts requiring event hooks on page transitions.

### Rules

- **R-6A370C45-001** MUST: Client-side documentation scripts coordinating dynamic page lifecycle hooks MUST register setup routines through document$.subscribe rather than attaching unmanaged listeners directly to the global window or document root.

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
