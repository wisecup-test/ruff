---
version: 2
name: cross-cutting-pythonversion-centralized-target-version-e306
description: "ruff_python_ast::PythonVersion Centralized Target Version Module Adoption: Rule Logic Requiring Version Range Comparisons"
metadata:
  actual:
    adr_id: e306adcd-b79b-458e-90b7-b54ed8712064
    status: accepted
    candidate_group_id: c42d91c7-5b3c-4af5-9c18-a8ebde635a9d
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/**
      - src/rules/**
---

# ruff_python_ast::PythonVersion Centralized Target Version Module Adoption: Rule Logic Requiring Version Range Comparisons

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Static analysis rule implementations requiring conditional behavior based on target language runtime versions.
- Test harness modules validating rule behavior across different target language version configurations.

### Rules

- **R-E306ADCD-001** SHOULD: Rule logic requiring version range comparisons SHOULD query methods provided on ruff_python_ast::PythonVersion or the linter configuration rather than performing ad-hoc ordinal calculations.

### Verify

- Discover and execute the repository test suite for lint rules to verify target version gating behaviors.
- Run the project static analysis and type verification checks to confirm all rule modules adhere to the shared version contract.

**Accept when:**

- All version-gated rule modules compile and execute tests successfully against configured target version variants without type discrepancies.
- Snapshot tests evaluating version-specific diagnostics converge with expected diagnostic outputs across all tested language variants.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated compiler type checks verifying exhaustive handling of version types.
- Verified by: Continuous integration test runs executing version-parameterized test suites.
- Verified by: Peer code review for all new or modified rule modules.
- Violation handling: Pull requests introducing raw or ad-hoc version representations will fail code review and build validation.
- Violation handling: Violations detected in existing rules must be refactored to use the central version abstraction before merging.
- Exception process: Exceptions must be submitted via architectural review with documented justification demonstrating why the centralized version abstraction is insufficient.
</enforcement>
