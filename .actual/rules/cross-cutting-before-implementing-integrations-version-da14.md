---
version: 2
name: cross-cutting-before-implementing-integrations-version-da14
description: "ty_module_resolver Incremental Query Contract Adoption: Before Implementing Integrations Versioned Dependencies Declared"
metadata:
  actual:
    adr_id: da14f773-136f-4f79-b49c-1c71cd29660b
    status: accepted
    candidate_group_id: 0e98f82d-f5dd-4798-b3fc-5af7947c869d
    evidence:
      source: deep
  scope:
    root: crates/ty_module_resolver
    paths:
      - src/**
---

# ty_module_resolver Incremental Query Contract Adoption: Before Implementing Integrations Versioned Dependencies Declared

Scope: applies to `crates/ty_module_resolver/src/**`.

These rules are ALWAYS ACTIVE for:
- All components and subsystems requiring Python module resolution, path discovery, or module listing.
- Database implementations supplying system and file storage context for language tooling.

### Rules

- **R-DA14F773-001** MUST: Before implementing integrations with versioned dependencies declared in the project manifest, consumers MUST inspect the repository dependency lock artifact to verify the exact resolved version and adhere to its published API contract.

### Verify

- Inspect the repository manifest to determine the workspace test runner and execute the module resolution test suite.
- Run the project contract verification checks to validate public API export compliance.

**Accept when:**

- All module resolution unit and integration tests execute successfully within the database harness.
- Public interfaces adhere to defined query contracts without exposing internal resolution details.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test pipelines executing the full database query verification suite.
- Verified by: Automated contract checks that detect unapproved public interface modifications.
- Violation handling: Direct filesystem access in module resolution paths triggers build failures and code review rejection.
- Violation handling: Unauthorized public API changes must be reverted or submitted through an architectural review.
- Exception process: Exceptions requiring custom resolution bypasses must be submitted to the architecture review board with performance justification.
</enforcement>
