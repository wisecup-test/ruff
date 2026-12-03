---
version: 2
name: cross-cutting-when-introducing-modifying-versioned-ext-e9fb
description: "ruff_linter Public API Contract Architecture: When Introducing Modifying Versioned External Dependency"
metadata:
  actual:
    adr_id: e9fb4e4b-6001-43fc-9dd3-c30e880e3b70
    status: accepted
    candidate_group_id: 465278e4-0448-488f-87d4-5222305ef378
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# ruff_linter Public API Contract Architecture: When Introducing Modifying Versioned External Dependency

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Public API surfaces of the linting engine, including diagnostic emitters, rule selector utilities, text locators, and suppression handlers.
- Rule submodules defining configurable behavior or custom options.

### Rules

- **R-E9FB4E4B-001** MUST: When introducing or modifying a versioned external dependency, developers MUST locate the project dependency manifest, inspect the authoritative lock artifact to determine the resolved version, and verify public API compatibility against that exact version.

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
