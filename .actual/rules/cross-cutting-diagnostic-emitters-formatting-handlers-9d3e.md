---
version: 2
name: cross-cutting-diagnostic-emitters-formatting-handlers-9d3e
description: "ruff_linter Public API Contract Architecture: Diagnostic Emitters Formatting Handlers Implement Builder"
metadata:
  actual:
    adr_id: 9d3ea8de-07f0-45c1-96e9-c83cfdeeeadf
    status: accepted
    candidate_group_id: 465278e4-0448-488f-87d4-5222305ef378
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# ruff_linter Public API Contract Architecture: Diagnostic Emitters Formatting Handlers Implement Builder

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Public API surfaces of the linting engine, including diagnostic emitters, rule selector utilities, text locators, and suppression handlers.
- Rule submodules defining configurable behavior or custom options.

### Rules

- **R-9D3EA8DE-001** SHOULD: Diagnostic emitters and formatting handlers SHOULD implement the builder pattern via chaining methods prefixed with with_ to configure display flags and applicability thresholds.

### Verify

- Discover the project workspace test runner and execute the unit and integration test suite covering public module interfaces.
- Execute the repository linting and static analysis harness to verify visibility constraints and trait derive completeness.

**Accept when:**

- All unit tests exercising constructors, builders, and accessor methods pass without error.
- Public module interfaces adhere to encapsulation constraints and compile with all declared trait derivations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying public API contracts and trait implementations.
- Verified by: Peer code review auditing encapsulation and builder method signatures.
- Violation handling: Pull requests exposing mutable public fields or missing canonical constructors are blocked until refactored.
- Violation handling: Compilation failures or test regressions triggered by public interface mismatches must be resolved prior to merging.
- Exception process: Exceptions require approval from architectural maintainers with documented justification demonstrating performance necessity.
</enforcement>
