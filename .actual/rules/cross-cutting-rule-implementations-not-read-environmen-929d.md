---
version: 2
name: cross-cutting-rule-implementations-not-read-environmen-929d
description: "LinterSettings Centralized Configuration Module Adoption: Rule Implementations Not Read Environmental Configuration"
metadata:
  actual:
    adr_id: 929d100d-0a70-432a-a31a-ad7eeb9402fc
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

# LinterSettings Centralized Configuration Module Adoption: Rule Implementations Not Read Environmental Configuration

Scope: applies to `crates/ruff_linter/src/checkers/ast/**`, `crates/ruff_linter/src/rules/**`.

These rules are ALWAYS ACTIVE for:
- All lint rule implementations and AST inspection checkers.
- Automated test harnesses exercising rule behavior, diagnostic generation, and configuration variations.

### Rules

- **R-929D100D-001** MUST_NOT: Rule implementations MUST NOT read environmental configuration or process arguments directly.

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
