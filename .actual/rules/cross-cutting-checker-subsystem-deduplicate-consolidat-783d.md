---
version: 2
name: cross-cutting-checker-subsystem-deduplicate-consolidat-783d
description: "ImportRequest Module Adoption for Automated Lint Fixes: Checker Subsystem Deduplicate Consolidate Multiple Importrequest"
metadata:
  actual:
    adr_id: 783d26de-904d-4e0d-b809-c7e907baff98
    status: accepted
    candidate_group_id: 8116a140-1ce0-4812-bac9-b3577b126ee1
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ImportRequest Module Adoption for Automated Lint Fixes: Checker Subsystem Deduplicate Consolidate Multiple Importrequest

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All linter rule implementations that produce automated fixes introducing external module or symbol references.
- Subsystem components responsible for resolving and scheduling AST and text transformations.

### Rules

- **R-783D26DE-001** MUST: The checker subsystem MUST deduplicate and consolidate multiple ImportRequest instances prior to applying final code edits.

### Verify

- Execute the project test runner across rule suites to verify import injection and fix behaviors.
- Run the repository static analysis and format check tasks to ensure rule implementations conform to workspace standards.

**Accept when:**

- All automated test suites for lint rules modifying imports execute cleanly without diagnostic regressions.
- Every fix introducing external symbols resolves imports via ImportRequest without duplicate or mislocated import statements.
- Static analysis confirms zero direct text manipulations or raw import string injections across rule implementations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated pull request validation test runs covering lint fix application and round-trip parsing.
- Verified by: Peer review of rule pull requests to confirm import mutations utilize ImportRequest.
- Violation handling: Pull requests introducing manual import text injections or bypassing ImportRequest will fail review and must be refactored before merging.
- Exception process: Exceptions must be requested through an architectural review issue detailing why structured import generation is insufficient for the targeted fix.
- Exception process: Approval requires consensus from core linter subsystem maintainers.
</enforcement>
