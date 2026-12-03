---
version: 2
name: cross-cutting-rule-test-fixtures-construct-settings-d961
description: "LinterSettings Centralized Configuration Module Adoption: Rule Test Fixtures Construct Settings Instances"
metadata:
  actual:
    adr_id: d961510b-e322-4754-8ec5-de67fe4b69d7
    status: accepted
    candidate_group_id: 3ae8ba3e-5ec0-47c1-81a6-d64881431ffd
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/checkers/ast/**
      - src/rules/**
---

# LinterSettings Centralized Configuration Module Adoption: Rule Test Fixtures Construct Settings Instances

Scope: applies to `crates/ruff_linter/src/checkers/ast/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All lint rule implementations and AST inspection checkers.
- Automated test harnesses exercising rule behavior, diagnostic generation, and configuration variations.

### Rules

- **R-D961510B-001** SHOULD: Rule test fixtures SHOULD construct test settings instances using the designated rule constructor methods.

### Verify

- Discover the repository build tool and execute the automated test suite targeting rule settings and diagnostics.
- Discover the repository lint and analysis commands to verify compliance with configuration boundaries.

**Accept when:**

- All automated test suites passing configurations through the settings module execute without diagnostic errors or regressions.
- Repository static validation confirms rule implementations derive configuration exclusively through the designated settings module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suite execution in continuous integration.
- Verified by: Static dependency analysis ensuring rules consume configuration only through the designated settings module.
- Verified by: Peer review of new and modified rule implementations.
- Violation handling: Build rejection upon unauthorized direct access to ambient configuration.
- Violation handling: Test failure when rules bypass the canonical settings initialization patterns.
- Exception process: Exceptions require review and approval from architectural maintainers with documented justification for custom configuration mechanisms.
</enforcement>
