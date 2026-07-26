# Standardize Public API Contracts Using Rust Visibility and Explicit Exports: Public Use Standard

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate exposes a testing framework that requires stable public interfaces for external consumption, with evidence showing explicit `pub` visibility markers on functions like `run`, `write_error`, `write_inconsistency`, `to_code_block_backtick_offsets`, `parse`, `files`, `configuration`, `should_expect_panic`, `iter`, `push`, `new`, and `match_file` across lib.rs, parser.rs, and matcher.rs
- The codebase demonstrates a pattern of using Rust's module system and visibility controls to establish clear boundaries between internal implementation details and public contracts, with derive macros (Clone, Debug, Default, Deserialize) used to generate standard trait implementations for data structures
- Integration with external libraries (ruff_db, ruff_python_ast, ruff_python_trivia, ruff_source_file, colored, camino, serde) requires well-defined public interfaces that maintain API stability while allowing internal refactoring
- The testing domain requires predictable, documented public APIs for test execution, parsing, matching, and error reporting to support both internal test runners and external tooling integration

## Problem Statement

Without explicit public API contract definitions, Rust modules risk exposing internal implementation details, creating unintended dependencies, and making breaking changes difficult to detect. The mdtest crate needs a consistent approach to defining public interfaces that balances external usability with internal flexibility, particularly for testing infrastructure that must remain stable across refactoring cycles.

## Decision

1. SHOULD: Public APIs SHOULD use standard library types (std::borrow::Cow, std::ops::Range) and established ecosystem types (camino::Utf8Path, serde::Deserialize) for interoperability

## Policy Block

- SHOULD Public APIs SHOULD use standard library types (std::borrow::Cow, std::ops::Range) and established ecosystem types (camino::Utf8Path, serde::Deserialize) for interoperability

In scope:
- All modules in the mdtest crate (lib.rs, parser.rs, matcher.rs)
- Public-facing functions for test execution, parsing, and matching
- Data structures exposed through public APIs
- Error reporting and diagnostic interfaces

Out of scope:
- Internal helper functions and private module implementation
- Third-party library internal APIs (ruff_db, ruff_python_ast internals)
- Test-only utilities not intended for external consumption
- Temporary or experimental APIs marked with internal visibility

## Rationale

- The evidence shows consistent use of `pub` markers across 3 files with 90.40% confidence, indicating an established pattern of explicit API contract definition rather than accidental exposure
- Rust's visibility system provides compile-time enforcement of API boundaries, preventing accidental coupling and enabling safe internal refactoring without breaking external consumers
- The use of derive macros for standard traits (Clone, Debug, Default, Deserialize) demonstrates a commitment to predictable, well-behaved public types that integrate cleanly with the Rust ecosystem
- The pattern aligns with Rust best practices for library design, where explicit visibility and trait derivation create maintainable, documentable public interfaces

## Consequences

Positive:
- Clear API boundaries enable safe internal refactoring without breaking external consumers, as private implementation details can change freely
- Explicit `pub` markers serve as documentation, making it immediately clear which functions and types are intended for external use
- Derived traits (Clone, Debug, Deserialize) provide consistent, predictable behavior across public types, reducing integration friction
- Compile-time visibility enforcement prevents accidental API surface expansion and catches breaking changes during development

Negative:
- Maintaining explicit visibility markers requires discipline and code review attention to prevent accidental public exposure of internal details
- Overly restrictive visibility may require future API expansion if legitimate use cases emerge that weren't anticipated
- Derived trait implementations may not always match desired semantics (e.g., Debug output exposing internal structure), requiring manual implementations
- Public API stability commitments constrain internal refactoring options, as changes must maintain backward compatibility

## Alternatives

- Use default module visibility and expose everything at the crate root (rejected)
  Rejected because: Default visibility creates unclear API boundaries, makes breaking changes difficult to detect, and exposes internal implementation details that should remain private
  When valid: Only appropriate for small, single-purpose crates with no internal structure
- Use pub(crate) for all internal APIs and reserve pub for external interfaces (accepted)
  When valid: This is the recommended approach and aligns with the detected pattern, using pub(crate) for cross-module internal APIs
- Manually implement all traits instead of using derive macros (rejected)
  Rejected because: Manual trait implementations increase maintenance burden and risk inconsistency, while derive macros provide correct, standard implementations for most cases
  When valid: Only when custom behavior is required (e.g., custom Debug formatting, specialized Clone logic)

## Risks

- Accidental public exposure of internal APIs through insufficient code review or automated tooling gaps
  Mitigation: Implement CI checks using cargo-public-api or similar tools to detect unintended API surface changes, require explicit review of all pub additions
  Owner: engineering team
- API stability commitments may constrain necessary internal refactoring or performance optimizations
  Mitigation: Use semantic versioning to communicate breaking changes, maintain internal flexibility through pub(crate) APIs, consider feature flags for experimental APIs
  Owner: engineering team
- Derived trait implementations may expose internal structure or create unintended API contracts
  Mitigation: Review all derive macros on public types, use manual implementations when custom behavior is needed, document trait semantics in API documentation
  Owner: engineering team

## Implementation Notes

- Use `pub` only for functions and types that are genuinely part of the external API; prefer `pub(crate)` for cross-module internal APIs
- Apply derive macros (Clone, Debug, Default, Deserialize) to public data structures unless custom behavior is required, documenting any manual implementations
- Group public API exports at the crate root (lib.rs) using `pub use` to create a clean, discoverable interface
- Document all public functions and types with rustdoc comments explaining purpose, usage, and any stability guarantees
- Consider using the `#[non_exhaustive]` attribute on public enums and structs to allow future field additions without breaking changes

## Continuation Context


Verify commands:
- grep -r 'pub fn\|pub struct\|pub enum\|pub trait' crates/mdtest/src/ | wc -l
- cargo doc --no-deps --package mdtest && echo 'Public API documentation generated'
- rg '#\[derive\(' crates/mdtest/src/ | grep -E '(Clone|Debug|Default|Deserialize)' | wc -l

Accept when:
- All public functions in lib.rs, parser.rs, and matcher.rs have explicit `pub` visibility markers
- Public data structures derive at least one standard trait (Clone, Debug, Default, or Deserialize)
- Cargo doc generates complete API documentation for all public items without warnings

## Enforcement

- Verified by: CI pipeline runs cargo-public-api to detect unintended API surface changes
- Verified by: Code review checklist includes verification of pub visibility justification
- Verified by: Automated rustdoc generation in CI fails on missing documentation for public items
- Violation handling: CI build fails if public API changes are detected without corresponding version bump
- Violation handling: Code review blocks merge if new pub items lack documentation or justification
- Violation handling: Quarterly API audit reviews public surface for unnecessary exposure
- Exception process: Document exception rationale in code comments explaining why internal API must be public
- Exception process: Obtain approval from module owner for any new public API additions
- Exception process: Track exceptions in architecture decision log for future review