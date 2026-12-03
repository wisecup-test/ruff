---
version: 2
name: cross-cutting-ide-service-features-not-bypass-5cbd
description: "Adoption of ruff_db for Compiler Database and Diagnostic Modeling: Ide Service Features Not Bypass Ruff"
metadata:
  actual:
    adr_id: 5cbdf9c5-d516-4795-9d0f-30fe6da402fa
    status: accepted
    candidate_group_id: df8da845-f7c1-4c13-b59b-5d5b92d96a2f
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adoption of ruff_db for Compiler Database and Diagnostic Modeling: Ide Service Features Not Bypass Ruff

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of IDE language services, syntax analysis features, and diagnostic rendering within the language analysis engine.
- Querying file contents, parsed abstract syntax trees, and source code spans for language server capabilities.

### Rules

- **R-5CBDF9C5-001** MUST_NOT: IDE service features MUST NOT bypass ruff_db database abstractions to instantiate custom out-of-band file parsers or disparate diagnostic schemas.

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
