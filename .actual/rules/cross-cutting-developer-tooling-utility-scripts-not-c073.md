---
version: 2
name: cross-cutting-developer-tooling-utility-scripts-not-c073
description: "Adoption of anyhow for Dynamic Error Handling in Developer Tooling: Developer Tooling Utility Scripts Not Define"
metadata:
  actual:
    adr_id: c07348ca-3c13-4000-a916-8a1511cc6826
    status: accepted
    candidate_group_id: ab6e28b4-e18b-46d2-b139-7089f3eae024
    evidence:
      source: deep
  scope:
    root: crates/ruff_dev
    paths:
      - src/**
---

# Adoption of anyhow for Dynamic Error Handling in Developer Tooling: Developer Tooling Utility Scripts Not Define

Scope: applies to `crates/ruff_dev/src/**`.

These rules are ALWAYS ACTIVE for:
- Development tooling commands, code generators, and schema export modules.
- Internal verification and synchronization test suites.
- Maintenance scripts performing filesystem I/O, parsing, and string generation.

### Rules

- **R-C07348CA-001** MUST_NOT: Developer tooling and utility scripts MUST_NOT define custom error enumerations when callers do not programmatically inspect or match on specific error variants.

### Verify

- Discover the workspace build and test execution command from repository configuration and run all developer tooling verification suites.
- Locate and execute the repository static analysis and linting command to ensure no prohibited custom error enums or unhandled panics exist in developer utility modules.

**Accept when:**

- All developer tooling commands and verification tests compile successfully and return standard error results without unhandled panics.
- All fallible operations in utility modules propagate errors using anyhow::Result and terminate cleanly when errors occur.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test workflows executing all developer command test suites.
- Verified by: Peer code reviews auditing error handling patterns and return types in developer utility modules.
- Violation handling: Pull requests introducing custom error enums in internal utility modules or unhandled panics will be flagged during review and blocked until converted to the standard error handling pattern.
- Exception process: Submit an architectural review request detailing the necessity for typed error discrimination in the affected module, obtaining sign-off from tooling maintainers.
</enforcement>
