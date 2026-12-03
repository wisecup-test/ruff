---
version: 2
name: cross-cutting-collections-hashmap-associative-mappings-bd89
description: "Adopt std::collections::HashMap for Associative Mappings and Rule Verification State: Global Static Redirect Lookup Tables Backed"
metadata:
  actual:
    adr_id: bd89fc31-ae60-4859-87b8-016ebc86a40e
    status: accepted
    candidate_group_id: 1424dad2-e5f3-4f61-ae8b-0c44dcf58021
    evidence:
      source: deep
  scope:
    root: crates/ruff_linter
    paths:
      - src/**
---

# Adopt std::collections::HashMap for Associative Mappings and Rule Verification State: Global Static Redirect Lookup Tables Backed

Scope: applies to `crates/ruff_linter/src/**`.

These rules are ALWAYS ACTIVE for:
- Static analysis rule inspection functions requiring in-memory identifier or symbol lookup tables
- Rule alias and redirect verification routines that validate code mappings against active rulesets
- Semantic checks requiring mutable state accumulation during AST traversal

### Rules

- **R-BD89FC31-001** MUST: Global or static redirect lookup tables backed by std::collections::HashMap MUST be initialized through thread-safe synchronization primitives to ensure safe concurrent access across analysis workers.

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
