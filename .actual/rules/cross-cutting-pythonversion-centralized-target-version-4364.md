---
version: 2
name: cross-cutting-pythonversion-centralized-target-version-4364
description: "ruff_python_ast::PythonVersion Centralized Target Version Module Adoption: Rule Implementations Semantic Analysis Checkers Requiring"
metadata:
  actual:
    adr_id: 4364382a-a72b-4928-bba9-4795e7f569e3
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

# ruff_python_ast::PythonVersion Centralized Target Version Module Adoption: Rule Implementations Semantic Analysis Checkers Requiring

Scope: applies to `crates/ruff_linter/src/checkers/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- Static analysis rule implementations requiring conditional behavior based on target language runtime versions.
- Test harness modules validating rule behavior across different target language version configurations.

### Rules

- **R-4364382A-001** MUST: All rule implementations and semantic analysis checkers requiring target language runtime version gating MUST adopt ruff_python_ast::PythonVersion as the single authoritative source of version identification.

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
