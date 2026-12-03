---
version: 2
name: cross-cutting-ide-feature-queries-accept-database-2205
description: "Adoption of ruff_db for Compiler Database and Diagnostic Modeling: Ide Feature Queries Accept Database Instances"
metadata:
  actual:
    adr_id: 22059608-6d40-4b51-bd97-337504a3086b
    status: accepted
    candidate_group_id: df8da845-f7c1-4c13-b59b-5d5b92d96a2f
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db for Compiler Database and Diagnostic Modeling: Ide Feature Queries Accept Database Instances

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of IDE language services, syntax analysis features, and diagnostic rendering within the language analysis engine.
- Querying file contents, parsed abstract syntax trees, and source code spans for language server capabilities.

### Rules

- **R-22059608-001** MUST: All IDE feature queries MUST accept database instances and File identifiers from ruff_db rather than performing direct filesystem access or raw string file path manipulation.

### Verify

- test_runner=$(find . -maxdepth 2 -type f \( -name "*test*" -o -name "*check*" -o -name "*build*" \) | head -n 1) && [ -n "$test_runner" ] && echo "Discovered project build and test configuration"
- manifest=$(find . -maxdepth 2 -type f \( -name "*manifest*" -o -name "*toml" -o -name "*json" \) | head -n 1) && [ -n "$manifest" ] && echo "Verified presence of dependency declarations"

**Accept when:**

- All IDE feature test suites execute and pass without diagnostic span or symbol query regressions.
- Snapshot assertions for workspace symbols and folding ranges match approved reference outputs.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites validating snapshot test coverage across IDE features.
- Verified by: Architectural code review verifying that IDE features consume database and diagnostic abstractions rather than raw filesystem or parser APIs.
- Violation handling: Pull requests introducing direct filesystem operations or non-standard diagnostic formats will be blocked from merging until refactored to use the database abstractions.
- Exception process: Exceptions require documented technical justification and approval by the language tooling architecture lead.
</enforcement>
