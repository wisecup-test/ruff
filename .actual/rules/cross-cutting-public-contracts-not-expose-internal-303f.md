---
version: 2
name: cross-cutting-public-contracts-not-expose-internal-303f
description: "ruff_linter Public API Contract Architecture: Public Contracts Not Expose Internal Mutable"
metadata:
  actual:
    adr_id: 303f7efc-b83f-4be2-8e7f-9117d163e73d
    status: accepted
    candidate_group_id: 465278e4-0448-488f-87d4-5222305ef378
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# ruff_linter Public API Contract Architecture: Public Contracts Not Expose Internal Mutable

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Public API surfaces of the linting engine, including diagnostic emitters, rule selector utilities, text locators, and suppression handlers.
- Rule submodules defining configurable behavior or custom options.

### Rules

- **R-303F7EFC-001** MUST_NOT: Public contracts MUST NOT expose internal mutable data structures directly, requiring callers to perform state inspection via read-only accessors or iterator interfaces.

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
