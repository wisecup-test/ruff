# Standardize Rust Type System for Data Modeling in Public API Modules: Public Data Structures

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase uses Rust's type system with explicit use declarations from std, third-party crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, colored, camino, serde), and derives to model data structures across public API surfaces
- Four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) in the mdtest crate exhibit consistent patterns of importing standard library types (std::fmt, std::ops, std::borrow, std::cmp, std::sync) and applying derive macros for trait implementations
- The pattern emerges from testing and diagnostic infrastructure that requires structured data representations with Display, Debug, Clone, Deserialize, and other standard traits for interoperability
- Public API contracts are established through pub visibility modifiers on functions and types that expose parsing, matching, diagnostic, and test execution capabilities
- The data modeling approach balances type safety through Rust's ownership system with ergonomic access patterns using Cow, Range, and wrapper types around external library primitives

## Problem Statement

Public API modules in the mdtest crate require consistent, type-safe data modeling that supports serialization, formatting, comparison, and interoperability with external diagnostic and parsing libraries while maintaining clear ownership semantics and avoiding runtime errors from improper type conversions or missing trait implementations.

## Decision

1. MUST: All public data structures exposed through API boundaries MUST use explicit Rust use declarations for std types (std::fmt, std::ops, std::borrow, std::cmp, std::sync) rather than relying on prelude imports

## Policy Block

- MUST All public data structures exposed through API boundaries MUST use explicit Rust use declarations for std types (std::fmt, std::ops, std::borrow, std::cmp, std::sync) rather than relying on prelude imports

In scope:
- All public structs, enums, and type aliases in the mdtest crate
- Data structures used in function signatures with pub visibility
- Types that cross module boundaries within the crates/mdtest directory
- Diagnostic, parser, and matcher data models

Out of scope:
- Internal implementation details not exposed through public APIs
- Private helper functions and closures
- Test-only data structures in #[cfg(test)] modules
- Third-party library internals (ruff_db, colored, camino, serde)

Exceptions:
- EXC-001: Legacy code interfacing with C FFI or unsafe blocks requires primitive types instead of wrapper types

## Rationale

- Evidence shows 4 files with 90.48% confidence consistently using std type imports and derive macros, indicating an established pattern rather than isolated occurrences
- The use of specialized types from ruff_* crates (TextRange, OneIndexed, Diagnostic) demonstrates integration with a domain-specific ecosystem that requires type compatibility
- Explicit use declarations improve code clarity and make dependencies visible at the module level, supporting maintainability in a multi-crate workspace
- Derive macros reduce boilerplate while ensuring consistent trait implementations across data structures that participate in serialization, comparison, and debugging workflows

## Consequences

Positive:
- Type safety prevents runtime errors from improper conversions between source positions, ranges, and offsets
- Explicit imports make dependencies traceable and support refactoring by surfacing all type usage at module boundaries
- Derive macros ensure consistent trait implementations without manual boilerplate, reducing maintenance burden
- Integration with serde::Deserialize enables configuration parsing and structured data interchange with external tools

Negative:
- Explicit use declarations increase verbosity at the top of each module compared to glob imports or prelude reliance
- Dependency on external crate types (ruff_*, colored, camino) creates coupling that may complicate version upgrades or crate replacement
- Derive macros can obscure actual trait implementations, making it harder to understand generated code behavior without macro expansion
- Cow types add cognitive overhead for developers unfamiliar with Rust's ownership semantics and borrow optimization patterns

## Alternatives

- Use primitive types (usize, u32) for all offsets and ranges instead of specialized wrapper types (rejected)
  Rejected because: Primitive types lack semantic meaning and type safety, allowing invalid operations like adding line numbers to byte offsets without compiler errors
  When valid: Only in performance-critical inner loops where profiling demonstrates wrapper type overhead is significant
- Rely on Rust prelude and glob imports (use std::*) instead of explicit use declarations (rejected)
  Rejected because: Glob imports obscure dependencies and make it difficult to track which types are actually used, complicating refactoring and dependency analysis
  When valid: Never for public API modules; acceptable only in small internal test utilities
- Manually implement all traits instead of using derive macros (rejected)
  Rejected because: Manual implementations increase maintenance burden and risk of inconsistent behavior across similar types without providing meaningful customization
  When valid: When trait implementation requires custom logic that cannot be expressed through derive attributes (e.g., custom Display formatting with domain-specific rules)

## Risks

- External crate API changes (ruff_db, ruff_source_file, ruff_text_size) may break type compatibility and require extensive refactoring across all modules
  Mitigation: Pin dependency versions in Cargo.toml and establish integration tests that verify type compatibility; monitor upstream changelogs for breaking changes
  Owner: engineering team
- Over-reliance on derive macros may lead to inefficient trait implementations for large data structures, causing performance degradation
  Mitigation: Profile hot paths and selectively replace derived implementations with manual optimized versions where measurements justify the complexity
  Owner: engineering team
- Explicit use declarations may become outdated as code evolves, leaving unused imports that clutter modules and confuse developers
  Mitigation: Enable Rust compiler warnings for unused imports (warn(unused_imports)) and integrate cargo clippy checks in CI to automatically detect stale declarations
  Owner: engineering team

## Implementation Notes

- Use cargo-expand to inspect derive macro expansions when debugging unexpected trait behavior or compiler errors
- Group use declarations by source: std types first, external crates second, internal crate modules third, maintaining alphabetical order within each group
- When adding new public data structures, consult existing patterns in diagnostic.rs and parser.rs for consistent derive attribute selection
- Document any manual trait implementations with comments explaining why derive was insufficient and what invariants the custom implementation maintains

## Continuation Context


Verify commands:
- grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | xargs -I {} sh -c 'echo {}; grep -A 5 "{}" | grep "#\[derive"'
- rg 'use std::(fmt|ops|borrow|cmp|sync)' crates/mdtest/src/ --count
- cargo clippy --all-targets -- -W unused-imports -D warnings
- cargo test --package mdtest -- --test-threads=1

Accept when:
- All public structs and enums in crates/mdtest/src/*.rs have explicit derive attributes for at least Debug
- Grep for 'use std::' returns matches in lib.rs, diagnostic.rs, parser.rs, and matcher.rs
- Cargo clippy reports no unused import warnings in the mdtest crate
- All tests in the mdtest package pass without type conversion errors

## Enforcement

- Verified by: Cargo clippy in CI pipeline with -W unused-imports and -D warnings flags
- Verified by: Code review checklist requiring explicit use declarations and appropriate derive attributes for new public types
- Verified by: Automated grep-based checks in pre-commit hooks verifying derive presence on public data structures
- Violation handling: CI build fails if clippy detects unused imports or missing standard derives on public types
- Violation handling: Pull requests blocked until code review confirms compliance with explicit import and derive patterns
- Violation handling: Quarterly codebase audits identify and remediate any violations that bypass automated checks
- Exception process: Document exception rationale in module-level comments with reference to this ADR
- Exception process: Obtain approval from at least one senior Rust engineer familiar with the mdtest crate architecture
- Exception process: Add #[allow(clippy::...)] attributes with explanatory comments for specific clippy rule exceptions