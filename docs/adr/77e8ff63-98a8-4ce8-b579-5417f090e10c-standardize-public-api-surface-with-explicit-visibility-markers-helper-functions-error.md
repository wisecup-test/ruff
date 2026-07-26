# Standardize Public API Surface with Explicit Visibility Markers: Helper Functions Error

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate exposes a testing framework with multiple modules (lib.rs, parser.rs, matcher.rs) that require clear API boundaries between public interfaces and internal implementation details
- Public functions like 'run', 'parse', 'match_file', 'files', 'configuration', and 'should_expect_panic' form the contract surface that external consumers depend on
- The codebase uses Rust's visibility system with explicit 'pub' markers to control API surface area and maintain encapsulation across module boundaries
- Internal utilities for error handling, snapshot management, and diagnostic filtering need protection from external coupling while remaining accessible within the crate

## Problem Statement

Without explicit and consistent visibility markers on API boundaries, internal implementation details may leak into the public contract surface, creating unintended coupling, breaking encapsulation, and making future refactoring difficult as consumers depend on unstable internals.

## Decision

1. SHOULD: Helper functions for error handling (write_error, write_inconsistency) SHOULD use restricted visibility unless part of the public contract

## Policy Block

- SHOULD Helper functions for error handling (write_error, write_inconsistency) SHOULD use restricted visibility unless part of the public contract

In scope:
- All Rust modules within the mdtest crate (lib.rs, parser.rs, matcher.rs)
- Public functions forming the testing framework API surface
- Data structures and types returned from or accepted by public functions
- Error types and diagnostic structures exposed to consumers

Out of scope:
- Private implementation details within individual functions
- Internal helper methods not part of the public contract
- Third-party dependencies (std, ruff_db, colored, serde) and their visibility rules
- Test-only code and fixtures

## Rationale

- The evidence shows consistent use of 'pub' markers on key API functions (run, parse, match_file, files, configuration, should_expect_panic) across three modules, indicating intentional API boundary design
- Explicit visibility control prevents accidental exposure of internal utilities like 'write_error', 'write_inconsistency', and 'to_code_block_backtick_offsets' which support the public API but are not intended for external use
- The pattern supports maintainability by allowing internal refactoring without breaking external consumers who depend only on the stable public contract
- Rust's visibility system provides compile-time enforcement of these boundaries, reducing the risk of unintended coupling

## Consequences

Positive:
- Clear API boundaries enable safe internal refactoring without breaking external consumers
- Compile-time enforcement of visibility rules prevents accidental exposure of implementation details
- Reduced coupling between modules improves testability and modularity
- Documentation and IDE tooling can clearly distinguish public API from internal utilities

Negative:
- Requires discipline to consistently apply visibility markers during development
- May require additional 'pub(crate)' markers for legitimate cross-module internal access
- Overly restrictive visibility can force awkward workarounds if boundaries are drawn incorrectly
- Initial API design requires careful consideration of what should be public versus internal

## Alternatives

- Make all functions public by default and rely on documentation to indicate intended API surface (rejected)
  Rejected because: Documentation-only boundaries are not enforced at compile time and lead to unintended coupling as consumers depend on undocumented internals
  When valid: Never recommended for library crates with external consumers
- Use a separate public facade module that re-exports only the intended API surface (deferred)
  Rejected because: Adds indirection but provides stronger guarantees about API stability; could be adopted if the current approach proves insufficient
  When valid: When the API surface needs stricter isolation or versioning guarantees
- Apply visibility markers inconsistently, marking functions public only when external use is discovered (rejected)
  Rejected because: Reactive approach leads to unstable APIs and forces breaking changes as visibility is adjusted post-release
  When valid: Never recommended for production code

## Risks

- Incorrectly marking internal functions as public creates unintended API surface that becomes difficult to remove without breaking changes
  Mitigation: Conduct API review during code review to verify visibility markers align with intended public contract; use tooling to detect unused public exports
  Owner: engineering team
- Overly restrictive visibility may force legitimate internal cross-module access to use workarounds or expose functions unnecessarily
  Mitigation: Use 'pub(crate)' for internal cross-module access; refactor module boundaries if visibility constraints indicate poor module design
  Owner: engineering team
- Public API surface may grow organically without intentional design, leading to bloated and inconsistent contracts
  Mitigation: Establish API design review process for new public functions; periodically audit public surface for consistency and necessity
  Owner: engineering team

## Implementation Notes

- Default to private visibility for all new functions; add 'pub' only when external access is explicitly required
- Use 'pub(crate)' for functions that need cross-module access within the crate but should not be exposed externally
- Document the intended purpose and stability guarantees of all public functions in their doc comments
- Consider using Rust's 'unreachable_pub' lint to detect public items that are never used outside the crate

## Continuation Context


Verify commands:
- grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|parse|match_file|files|configuration|should_expect_panic)'
- cargo doc --no-deps --package mdtest && ls target/doc/mdtest/
- rg 'pub\s+fn\s+(write_error|write_inconsistency|to_code_block_backtick_offsets)' crates/mdtest/src/ || echo 'Internal functions properly restricted'

Accept when:
- All intended public API functions (run, parse, match_file, files, configuration, should_expect_panic) are marked 'pub' and appear in generated documentation
- Internal helper functions (write_error, write_inconsistency, to_code_block_backtick_offsets) are not marked 'pub' or use 'pub(crate)' for internal access
- Cargo doc generates documentation only for the intended public API surface without exposing internal implementation details

## Enforcement

- Verified by: Code review process verifies visibility markers align with API design intent
- Verified by: Rust compiler enforces visibility rules at compile time
- Verified by: CI pipeline runs 'cargo doc' to verify public API surface matches expectations
- Verified by: Optional: Enable 'unreachable_pub' lint to detect unused public exports
- Violation handling: Compiler errors prevent accidental access to private functions from external crates
- Violation handling: Code review feedback requests justification for new 'pub' markers on functions
- Violation handling: Breaking changes to public API require major version bump per semantic versioning
- Exception process: Exceptions to visibility rules require explicit justification in code review
- Exception process: Temporary public exposure for experimental features must be documented with stability warnings
- Exception process: API design review board approves additions to the public contract surface