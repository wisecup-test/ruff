---
version: 2
name: cross-cutting-regex-ide-text-analysis-symbol-fb7f
description: "Adopt regex::Regex for IDE Text Analysis and Symbol Matching: Regular Expression Patterns Scoped Lexical Boundary"
metadata:
  actual:
    adr_id: fb7f582d-68e3-474a-91d1-ad901796e409
    status: accepted
    candidate_group_id: 4af2c1c1-0c95-4d4b-8349-ca23b6b91565
    evidence:
      source: deep
  scope:
    root: crates/ty_ide
    paths:
      - src/**
---

# Adopt regex::Regex for IDE Text Analysis and Symbol Matching: Regular Expression Patterns Scoped Lexical Boundary

Scope: applies to `crates/ty_ide/src/**`.

These rules are ALWAYS ACTIVE for:
- Lexical pattern matching, markup block detection, and docstring formatting within language service modules.
- Symbol name query filtering and matching algorithms in IDE navigation features.

### Rules

- **R-FB7F582D-001** SHOULD: Regular expression patterns SHOULD be scoped to lexical boundary normalization, markup fence detection, and query filtering rather than substituted for semantic abstract syntax tree traversals.

### Verify

- Discover the test execution configuration from the project repository and execute the unit and snapshot test suites covering language services.
- Inspect the repository dependency resolution artifact to confirm the exact resolved version of the regular expression library aligns with declared specifications.

**Accept when:**

- All unit and snapshot test suites covering docstring rendering and symbol querying pass without regressions.
- All static regular expressions in language service routines are initialized via thread-safe lazy containers without per-invocation recompilation.
- The dependency resolution artifact confirms the exact resolved version of the regular expression library matches the project lock definition.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration verification pipelines running the test suite for language service modules.
- Verified by: Peer code review ensuring pattern matching routines encapsulate regular expressions and use static lazy initialization.
- Violation handling: Pull requests introducing runtime recompilation of static patterns or unauthorized parsing dependencies will be rejected during automated checks and code review.
- Exception process: Submit an architectural proposal detailing why precompiled static regular expressions or standard matching facilities cannot fulfill the specific dynamic text processing requirement.
- Exception process: Obtain sign-off from language service module maintainers before introducing alternative pattern engines or non-static regex instantiations.
</enforcement>
