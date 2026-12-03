---
version: 2
name: cross-cutting-developers-inspect-workspace-dependency-997b
description: "ImportRequest Module Adoption for Automated Lint Fixes: Developers Inspect Workspace Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: 997b5e97-883a-459c-ba00-b8ecd84d9ca4
    status: accepted
    candidate_group_id: 8116a140-1ce0-4812-bac9-b3577b126ee1
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/rules/**
---

# ImportRequest Module Adoption for Automated Lint Fixes: Developers Inspect Workspace Dependency Manifest Resolution

Scope: applies to `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All linter rule implementations that produce automated fixes introducing external module or symbol references.
- Subsystem components responsible for resolving and scheduling AST and text transformations.

### Rules

- **R-997B5E97-001** MUST: Developers MUST inspect the workspace dependency manifest and resolution artifact to resolve the authoritative locked dependency versions before authoring or modifying rules.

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
