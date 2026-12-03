---
version: 2
name: cross-cutting-rule-specific-configurations-defined-typ-7bb8
description: "LinterSettings Centralized Configuration Module Adoption: Rule Specific Configurations Defined Typed Member"
metadata:
  actual:
    adr_id: 7bb89444-6151-42e3-8709-82a38b0c438a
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

# LinterSettings Centralized Configuration Module Adoption: Rule Specific Configurations Defined Typed Member

Scope: applies to `crates/ruff_linter/src/checkers/ast/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All lint rule implementations and AST inspection checkers.
- Automated test harnesses exercising rule behavior, diagnostic generation, and configuration variations.

### Rules

- **R-7BB89444-001** MUST: Rule-specific configurations MUST be defined as typed member structures within the centralized settings module.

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
