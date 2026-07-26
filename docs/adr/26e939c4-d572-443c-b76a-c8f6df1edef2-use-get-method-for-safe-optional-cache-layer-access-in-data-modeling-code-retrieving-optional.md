# Use .get() Method for Safe Optional Cache Layer Access in Data Modeling: Code Retrieving Optional

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework that parses test files, code blocks, and diagnostic snapshots, requiring frequent lookups of optional data structures
- Test execution involves retrieving cached directives, file references, and code block metadata where entries may or may not exist depending on test configuration and markdown structure
- The codebase uses Rust's Option<T> type extensively for modeling optional data, requiring safe access patterns that avoid panics when keys are absent
- Multiple modules (lib.rs, parser.rs, matcher.rs) independently adopted the .get() method pattern for accessing HashMap, Vec, and similar collection types, indicating organic convergence on this approach

## Problem Statement

When accessing cached or indexed data structures in data modeling layers, direct indexing operations (e.g., map[key] or vec[index]) can panic at runtime if the key or index is absent. This creates fragility in test execution pipelines where optional configuration, variable markdown structure, and conditional diagnostics require graceful handling of missing data without terminating the process.

## Decision

1. SHOULD: Code retrieving optional cached data SHOULD explicitly handle the None case with pattern matching, if-let, or combinators (map, and_then, unwrap_or)

## Policy Block

- SHOULD Code retrieving optional cached data SHOULD explicitly handle the None case with pattern matching, if-let, or combinators (map, and_then, unwrap_or)

In scope:
- HashMap, BTreeMap, and similar associative collection access in mdtest modules
- Vec and slice indexing operations where bounds are not statically guaranteed
- Directive lookups (self.section.directives.get, self.directives.get)
- File and code block retrieval (self.suite.files.get, test_file.code_blocks.get)
- Regex capture group access (caps.get)

Out of scope:
- Array access with compile-time constant indices
- Collection access immediately following insertion or construction where presence is guaranteed
- Internal data structures with documented invariants ensuring key/index presence

## Rationale

- The pattern appears consistently across 3 files (lib.rs, parser.rs, matcher.rs) with 90.40% confidence, indicating established practice rather than isolated usage
- Rust's type system enforces explicit handling of Option<T> returned by .get(), preventing silent failures and making absence handling visible in the code
- The mdtest domain requires resilience to variable input structure (markdown files with optional directives, varying code block counts, conditional diagnostics), making safe access critical for reliability
- The .get() pattern aligns with Rust idioms and leverages the standard library's safety guarantees without requiring custom error handling infrastructure

## Consequences

Positive:
- Eliminates runtime panics from out-of-bounds or missing-key access, improving test execution stability
- Makes optional data access explicit in the type system, improving code readability and maintainability
- Enables graceful degradation when optional configuration or test metadata is absent
- Reduces debugging time by preventing crashes in favor of explicit None handling

Negative:
- Requires additional boilerplate for Option handling compared to direct indexing in languages with null references
- May obscure logic flow when deeply nested Option combinators are used instead of early returns
- Slightly increases verbosity at call sites compared to direct indexing syntax

## Alternatives

- Use direct indexing with expect() and descriptive panic messages (rejected)
  Rejected because: Panics terminate test execution and provide poor user experience; the mdtest framework should handle missing data gracefully rather than crashing
  When valid: Only in internal code paths where absence indicates a programming error rather than variable input
- Implement custom Result-based access methods that return domain-specific errors (rejected)
  Rejected because: Adds complexity and custom error types without significant benefit over Option<T> for simple presence/absence semantics
  When valid: When access failures require rich error context for user-facing diagnostics
- Pre-validate all keys/indices and use unchecked access for performance (rejected)
  Rejected because: Increases code complexity and maintenance burden; performance gains are negligible for test execution workloads
  When valid: In performance-critical hot paths with profiling evidence of access overhead

## Risks

- Developers may inconsistently apply .get() pattern, mixing safe and unsafe access methods
  Mitigation: Add clippy lints (clippy::indexing_slicing) to CI pipeline to detect direct indexing; document pattern in contribution guidelines
  Owner: engineering team
- Deeply nested Option handling with combinators may reduce code clarity
  Mitigation: Prefer early returns with if-let or match for complex logic; reserve combinators for simple transformations
  Owner: code reviewers
- Silent None handling may mask logic errors where data was expected to exist
  Mitigation: Log or emit warnings when unexpected None values are encountered; use expect() with clear messages for programming errors
  Owner: engineering team

## Implementation Notes

- Replace HashMap/BTreeMap indexing (map[key]) with map.get(&key) and handle the Option<&V> result
- Replace Vec/slice indexing (vec[idx]) with vec.get(idx) when index bounds are not guaranteed
- Use pattern matching (if let Some(value) = collection.get(key)) for simple presence checks
- Use Option combinators (.map(), .and_then(), .unwrap_or()) for transformations and defaults
- Document invariants when direct indexing is safe (e.g., 'index guaranteed by prior bounds check')

## Continuation Context


Verify commands:
- grep -r '\[.*\]' crates/mdtest/src/*.rs | grep -v '.get(' | grep -v '// safe:' | wc -l
- cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep 'crates/mdtest' | wc -l
- rg '\.get\(' crates/mdtest/src/ | wc -l

Accept when:
- All HashMap, BTreeMap, and Vec access in mdtest modules uses .get() method unless documented as safe
- Clippy indexing_slicing lint produces zero warnings for mdtest crate
- Code review checklist includes verification of safe collection access patterns

## Enforcement

- Verified by: Clippy lint clippy::indexing_slicing enabled in CI pipeline with deny warnings
- Verified by: Code review checklist item for safe collection access patterns
- Verified by: Automated grep-based verification in pre-commit hooks
- Violation handling: CI build fails on clippy::indexing_slicing warnings
- Violation handling: Code review blocks merge until direct indexing is replaced with .get() or documented as safe
- Violation handling: Existing violations tracked as technical debt items with priority based on code path criticality
- Exception process: Developer documents invariant guaranteeing key/index presence with inline comment
- Exception process: Code reviewer verifies invariant holds across all call sites
- Exception process: Exception documented in ADR amendments if pattern becomes widespread