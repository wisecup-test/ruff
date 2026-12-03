---
version: 2
name: cross-cutting-language-intelligence-endpoints-return-o-af20
description: "Public Query Contract Boundaries for Database-Driven Language Services: Language Intelligence Endpoints Return Optional Empty"
metadata:
  actual:
    adr_id: af20ef19-babb-4b72-a92c-1e73f68603fd
    status: accepted
    candidate_group_id: e5a3fba1-2ef3-4e95-8500-afae435aadd6
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Public Query Contract Boundaries for Database-Driven Language Services: Language Intelligence Endpoints Return Optional Empty

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- All public API modules delivering language server features, code intelligence, symbol search, code actions, and refactoring queries.
- All consumer-facing query endpoints intended for integration with editor protocols or testing harnesses.

### Rules

- **R-AF20EF19-001** SHOULD: Language intelligence endpoints SHOULD return optional or empty collection structures when symbols cannot be resolved rather than panicking or surfacing compiler diagnostics directly.

### Verify

- Discover the project test runner and execute the language service integration test suite.
- Discover and run the repository public API contract verification checks.

**Accept when:**

- All language service endpoints expose stateless public functions taking database context and position coordinates.
- Query responses return protocol-agnostic transfer structures without exposing internal AST or semantic tree nodes.
- Automated test suites verify cursor-driven query contracts against snapshot fixtures across multi-file scenarios.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks validating public module export signatures.
- Verified by: Cursor-driven snapshot test suites exercising query contracts across diverse language structures.
- Verified by: Architecture linting preventing internal compiler types from leaking into public interface return types.
- Violation handling: Pull requests exposing mutable state, internal AST references, or bypassing database context parameters will be rejected by CI.
- Violation handling: Violations must be remediated to conform to the functional database query contract before branch merge.
- Exception process: Proposed contract exceptions must be submitted via an architecture review request detailing why database-backed query encapsulation is technically infeasible.
- Exception process: Exceptions require formal written sign-off from the language platform maintainers before merging.
</enforcement>
