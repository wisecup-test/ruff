---
version: 2
name: cross-cutting-consumer-discover-project-dependency-man-6c08
description: "Public Query Contract Boundaries for Database-Driven Language Services: Consumer Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 6c0893ae-a22b-40ab-b90b-610a5b8fed6c
    status: accepted
    candidate_group_id: e5a3fba1-2ef3-4e95-8500-afae435aadd6
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Public Query Contract Boundaries for Database-Driven Language Services: Consumer Discover Project Dependency Manifest Lock

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- All public API modules delivering language server features, code intelligence, symbol search, code actions, and refactoring queries.
- All consumer-facing query endpoints intended for integration with editor protocols or testing harnesses.

### Rules

- **R-6C0893AE-001** MUST: The consumer MUST discover the project dependency manifest and lock artifact to resolve and verify exact pinned dependency versions before implementing or modifying public contracts.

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
