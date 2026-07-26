# Enforce Public API Surface Contracts Through Explicit Visibility Markers: Public Functions Documented

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase uses Rust's visibility system to define public API boundaries across three mdtest crate modules (lib.rs, parser.rs, matcher.rs), establishing clear contracts between internal implementation and external consumers
- Public functions (run, write_error, write_inconsistency, to_code_block_backtick_offsets, parse, files, configuration, should_expect_panic, iter, push, new, match_file) serve as documented entry points requiring stability guarantees
- The pattern emerged in a testing infrastructure context where API stability is critical for downstream consumers while allowing internal refactoring flexibility
- Standard library types (std::backtrace, std::fmt, std::borrow::Cow, std::ops::Range) and external dependencies (camino, colored, ruff_db, ruff_python_ast, serde) are used throughout the implementation

## Problem Statement

Without explicit visibility markers and documented public API contracts, codebases risk exposing internal implementation details, creating unintended dependencies, and preventing safe refactoring. This increases maintenance burden and security surface area while reducing the ability to evolve internal structures without breaking downstream consumers.

## Decision

1. SHOULD: Public API functions SHOULD be documented with purpose, parameters, and return values

## Policy Block

- SHOULD Public API functions SHOULD be documented with purpose, parameters, and return values

In scope:
- All Rust modules defining public APIs (lib.rs, parser.rs, matcher.rs)
- Functions serving as entry points for external consumers
- Type definitions and traits exposed across crate boundaries
- Configuration and data structures returned from public functions

Out of scope:
- Private helper functions and internal utilities
- Implementation details not exposed through public API
- Test-only code and fixtures
- Internal data structures not returned from public functions

## Rationale

- The evidence shows consistent use of 'pub' markers across 3 files with 90.40% confidence, indicating an established pattern rather than ad-hoc visibility decisions
- Explicit API contracts enable safe internal refactoring while maintaining backward compatibility for downstream consumers
- Clear visibility boundaries reduce security surface area by preventing unintended exposure of internal implementation details
- The pattern aligns with Rust's module system design philosophy of explicit visibility and encapsulation

## Consequences

Positive:
- Clear separation between public API contracts and internal implementation enables safe refactoring
- Reduced security surface area through explicit control of exposed functionality
- Improved maintainability through documented module boundaries and stable interfaces
- Better compile-time guarantees preventing accidental exposure of internal details

Negative:
- Additional cognitive overhead required to design and maintain public API boundaries
- Potential for over-engineering with excessive abstraction layers
- Breaking changes to public APIs require careful versioning and migration planning
- Documentation burden increases for all public-facing functions

## Alternatives

- Make all functions public by default and rely on documentation to indicate intended usage (rejected)
  Rejected because: Lacks compile-time enforcement of API boundaries, increases security surface area, and prevents safe refactoring of internal implementation
  When valid: Never recommended in production codebases requiring stability guarantees
- Use module-level privacy with selective re-exports through facade pattern (deferred)
  Rejected because: Not rejected; complementary approach that could enhance the current pattern
  When valid: When additional abstraction layers are needed for complex API surfaces
- Implement trait-based contracts instead of direct function visibility (rejected)
  Rejected because: Adds unnecessary complexity for simple function-based APIs without clear polymorphism requirements
  When valid: When multiple implementations of the same contract are needed

## Risks

- Public API surface may grow unchecked without governance, increasing maintenance burden
  Mitigation: Establish API review process requiring justification for new public functions; conduct quarterly API surface audits
  Owner: engineering team
- Breaking changes to public APIs may impact downstream consumers without visibility into usage patterns
  Mitigation: Implement deprecation warnings before removal; maintain changelog documenting API changes; use semantic versioning
  Owner: engineering team
- Inconsistent application of visibility patterns across modules may create confusion
  Mitigation: Document visibility guidelines in contribution guide; enforce through code review and linting rules
  Owner: engineering team

## Implementation Notes

- Use 'pub' keyword explicitly for all functions intended as public API entry points (run, parse, match_file, etc.)
- Organize modules with clear separation: public API functions at module root, internal helpers in private submodules or marked without 'pub'
- Document public functions with rustdoc comments including examples, parameters, return values, and error conditions
- Consider using 'pub(crate)' for functions that need visibility within the crate but should not be exposed externally
- Run 'cargo doc' to verify public API documentation completeness and clarity

## Continuation Context


Verify commands:
- grep -r 'pub fn' crates/mdtest/src/ | wc -l
- rg '^pub fn' crates/mdtest/src/lib.rs crates/mdtest/src/parser.rs crates/mdtest/src/matcher.rs
- cargo doc --no-deps --document-private-items 2>&1 | grep -i warning

Accept when:
- All public API functions are explicitly marked with 'pub' visibility modifier
- Grep commands identify consistent use of 'pub fn' patterns across lib.rs, parser.rs, and matcher.rs
- Cargo doc generates documentation without warnings for public API surface

## Enforcement

- Verified by: Code review process checking for appropriate visibility modifiers on new functions
- Verified by: Automated linting with clippy rules for missing documentation on public items
- Verified by: CI pipeline running 'cargo doc' to verify documentation completeness
- Violation handling: Pull requests exposing new public APIs without documentation are blocked
- Violation handling: Clippy warnings for missing_docs on public items treated as CI failures
- Violation handling: Quarterly API surface audits identify and remediate undocumented or unnecessary public functions
- Exception process: Exceptions for internal-only crates may skip documentation requirements with team lead approval
- Exception process: Experimental APIs may use 'pub' with explicit unstable markers and documentation warnings
- Exception process: Exception requests must document rationale and expected timeline for compliance