---
version: 2
name: cross-cutting-consumers-identify-repository-dependency-9b25
description: "ruff_diagnostics Diagnostic Edit and Fix Domain Model: Consumers Identify Repository Dependency Manifest Verify"
metadata:
  actual:
    adr_id: 9b2539e3-6d2f-4af9-8c9a-fe9ab6e5b3db
    status: accepted
    candidate_group_id: d5f83fa4-36be-4346-ba1a-bf016d1b2285
    evidence:
      source: deep
  scope:
    root: crates/ruff_diagnostics
    paths:
      - src/**
---

# ruff_diagnostics Diagnostic Edit and Fix Domain Model: Consumers Identify Repository Dependency Manifest Verify

Scope: applies to `crates/ruff_diagnostics/src/**`.

These rules are ALWAYS ACTIVE for:
- All diagnostic rule implementations that propose code fixes or transformations.
- Internal modules responsible for source mapping, edit representation, and fix execution.

### Rules

- **R-9B2539E3-001** MUST: Consumers MUST identify the repository dependency manifest and verify the exact resolved version recorded in the active lock or resolution artifact before introducing or updating module dependencies.

### Verify

- Discover and execute the project test runner to validate domain modeling contracts and transformation suites.
- Discover and run repository lint and static analysis verification scripts across diagnostic modules.

**Accept when:**

- All diagnostic edit and fix implementations conform to the domain model contracts with explicit safety categorization.
- Static verification and test suites pass with zero unregistered transformation structures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites validating diagnostic edit ranges and source mapping contracts.
- Verified by: Repository static analysis and architecture review during pull request evaluation.
- Violation handling: Compilation failure on incompatible domain model contract usage.
- Violation handling: Pull request rejection for diagnostic rules circumventing safe and unsafe edit abstractions.
- Exception process: Deviations require approval from core engine maintainers and must be documented in diagnostic architecture review records.
- Exception process: Any exception must supply a formal rationale explaining why derive-backed transformation primitives cannot model the domain entity.
</enforcement>
