---
version: 2
name: cross-cutting-diagnostic-modifications-automated-fixes-f800
description: "ruff_diagnostics Diagnostic Edit and Fix Domain Model: Diagnostic Modifications Automated Fixes Modeled Ruff"
metadata:
  actual:
    adr_id: f8007ae6-ff92-4d48-a4d5-4aa25f9b101a
    status: accepted
    candidate_group_id: d5f83fa4-36be-4346-ba1a-bf016d1b2285
    evidence:
      source: deep
  scope:
    root: crates/ruff_diagnostics
    paths:
      - src/**
---

# ruff_diagnostics Diagnostic Edit and Fix Domain Model: Diagnostic Modifications Automated Fixes Modeled Ruff

Scope: applies to `crates/ruff_diagnostics/src/**`.

These rules are ALWAYS ACTIVE for:
- All diagnostic rule implementations that propose code fixes or transformations.
- Internal modules responsible for source mapping, edit representation, and fix execution.

### Rules

- **R-F8007AE6-001** MUST: Diagnostic modifications and automated fixes MUST be modeled using the ruff_diagnostics domain model via derive-backed value types rather than ad-hoc text manipulation structures.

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
