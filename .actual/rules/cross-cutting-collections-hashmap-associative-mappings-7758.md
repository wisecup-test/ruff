---
version: 2
name: cross-cutting-collections-hashmap-associative-mappings-7758
description: "Adopt std::collections::HashMap for Associative Mappings and Rule Verification State: Modules Performing Membership Verification Key Lookups"
metadata:
  actual:
    adr_id: 77580603-6267-4e3a-a5ff-3b53a8f3408d
    status: accepted
    candidate_group_id: 1424dad2-e5f3-4f61-ae8b-0c44dcf58021
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adopt std::collections::HashMap for Associative Mappings and Rule Verification State: Modules Performing Membership Verification Key Lookups

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Static analysis rule inspection functions requiring in-memory identifier or symbol lookup tables
- Rule alias and redirect verification routines that validate code mappings against active rulesets
- Semantic checks requiring mutable state accumulation during AST traversal

### Rules

- **R-77580603-001** MUST: Modules performing membership verification or key lookups MUST query std::collections::HashMap using direct key references rather than iterating sequentially through collection entries.

### Verify

- Discover the project test runner and execute the unit and integration test suite to verify rule redirect lookups and rule evaluation assertions.
- Discover and run the project linting and static analysis verification suite to ensure compliant data structure usage across inspection rules.

**Accept when:**

- All unit tests exercising rule redirect tables and AST identifier lookups pass without panics or assertion failures.
- Static analysis and test verification workflows complete with zero errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executed during continuous integration workflows.
- Verified by: Peer code review evaluating associative collection choices and state encapsulation in rule definitions.
- Violation handling: Pull requests introducing unencapsulated linear searches or uncoordinated lookup mechanisms will be flagged during review for remediation.
- Violation handling: Test failures caused by conflicting redirect lookups or unhandled map lookups will block merge validation.
- Exception process: Performance-critical rule hot spots requiring specialized low-overhead data structures must document benchmark measurements and obtain approval from the architectural review team.
</enforcement>
