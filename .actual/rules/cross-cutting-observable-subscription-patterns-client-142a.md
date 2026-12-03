---
version: 2
name: cross-cutting-observable-subscription-patterns-client-142a
description: "Document Observable Subscription Pattern via document$.subscribe: Observable Subscription Patterns Client Side Presentation"
metadata:
  actual:
    adr_id: 142abaf4-3f89-4a0f-931c-974554749d13
    status: accepted
    candidate_group_id: 52929cad-fd81-4e31-a4ee-dbb30edc314f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - docs/js/**
---

# Document Observable Subscription Pattern via document$.subscribe: Observable Subscription Patterns Client Side Presentation

Scope: applies to `docs/js/**`.

These rules are ALWAYS ACTIVE for:
- Client-side document extension scripts requiring event hooks on page transitions.

### Rules

- **R-142ABAF4-001** MUST_NOT: Observable subscription patterns in client-side presentation scripts MUST NOT be treated as cross-service message queue integration boundaries.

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
