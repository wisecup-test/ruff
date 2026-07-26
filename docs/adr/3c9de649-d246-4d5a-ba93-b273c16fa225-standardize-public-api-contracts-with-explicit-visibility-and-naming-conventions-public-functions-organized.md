# Standardize Public API Contracts with Explicit Visibility and Naming Conventions: Public Functions Organized

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate exposes public APIs across three core modules (lib.rs, parser.rs, matcher.rs) that require consistent visibility and contract definitions
- Public functions including 'run', 'write_error', 'write_inconsistency', 'parse', 'files', 'configuration', 'iter', 'push', 'new', and 'match_file' form the external interface boundary
- The codebase integrates external dependencies (ruff_db, ruff_python_ast, ruff_python_trivia, ruff_source_file, colored, camino, serde) requiring stable contract definitions
- Testing and diagnostic workflows depend on well-defined public contracts for snapshot filtering, error reporting, and file matching operations

## Problem Statement

Without standardized public API contract definitions and visibility controls, external consumers face inconsistent interfaces, unclear stability guarantees, and potential breaking changes when internal implementation details leak into the public surface area.

## Decision

1. SHOULD: Public API functions SHOULD be organized into logical modules (lib.rs for execution, parser.rs for parsing, matcher.rs for matching) with clear separation of concerns

## Policy Block

- SHOULD Public API functions SHOULD be organized into logical modules (lib.rs for execution, parser.rs for parsing, matcher.rs for matching) with clear separation of concerns

In scope:
- All functions marked with 'pub' visibility in mdtest crate modules
- Public types and traits exposed through module boundaries
- External-facing error handling and diagnostic functions
- Configuration and file parsing interfaces

Out of scope:
- Internal helper functions without pub visibility
- Private implementation details and data structures
- Test-only utilities and mocking infrastructure
- Internal caching and optimization layers

## Rationale

- The evidence shows consistent use of 'pub' modifiers across 3 files with 90.40% confidence, indicating an established pattern of explicit visibility control
- Named public functions (run, parse, match_file, write_error, etc.) demonstrate intentional API design with clear action-oriented naming
- Integration with stable external dependencies (std, ruff_db, camino, serde) provides type safety and contract stability for public interfaces
- Separation across lib.rs, parser.rs, and matcher.rs modules indicates architectural intent to organize public contracts by functional domain

## Consequences

Positive:
- Clear contract boundaries enable external consumers to distinguish stable public APIs from internal implementation details
- Consistent naming conventions improve API discoverability and reduce cognitive load for developers
- Explicit visibility modifiers prevent accidental exposure of internal types and enable safer refactoring
- Modular organization allows independent evolution of parsing, matching, and execution concerns

Negative:
- Strict visibility controls may require additional wrapper types or re-exports when internal types need limited external exposure
- Maintaining consistent naming conventions across modules requires ongoing code review discipline
- Public API stability guarantees may slow internal refactoring when implementation changes affect exposed contracts

## Alternatives

- Use implicit visibility with pub(crate) for internal APIs and pub for truly external interfaces (rejected)
  Rejected because: Evidence shows explicit 'pub' usage without pub(crate) qualifiers, indicating preference for binary public/private distinction
  When valid: When fine-grained visibility control within a workspace is required
- Consolidate all public APIs into a single facade module rather than distributing across lib.rs, parser.rs, matcher.rs (rejected)
  Rejected because: Current modular organization aligns with functional domains and provides better separation of concerns
  When valid: When API surface is small enough that a single module provides sufficient organization
- Use trait-based contracts instead of direct function exports for extensibility (deferred)
  Rejected because: Current evidence shows function-based APIs; trait adoption would require broader architectural changes
  When valid: When plugin systems or alternative implementations need to satisfy the same contracts

## Risks

- Public API changes may break external consumers without proper versioning and deprecation cycles
  Mitigation: Implement semantic versioning and deprecation warnings before removing or changing public APIs
  Owner: engineering team
- Inconsistent naming conventions may emerge as new public APIs are added without clear guidelines
  Mitigation: Document naming conventions in contribution guidelines and enforce through code review
  Owner: engineering team
- Over-exposure of internal types through public function signatures may create unintended coupling
  Mitigation: Use newtype patterns and wrapper types to isolate internal representations from public contracts
  Owner: engineering team

## Implementation Notes

- Audit all 'pub' functions in lib.rs, parser.rs, and matcher.rs to ensure they follow verb/noun naming conventions
- Document public API contracts with rustdoc comments including examples, panics, and errors sections
- Use cargo-public-api or similar tools to track public API surface changes across releases
- Consider creating a public API integration test suite that validates contract stability

## Continuation Context


Verify commands:
- grep -r 'pub fn' crates/mdtest/src/*.rs | grep -E '(run|parse|match_file|write_error|files|configuration|iter|push|new)'
- cargo doc --no-deps --package mdtest && test -d target/doc/mdtest
- cargo public-api --simplified crates/mdtest 2>/dev/null || echo 'Install cargo-public-api for API tracking'

Accept when:
- All public functions in mdtest crate use explicit 'pub' visibility and follow verb/noun naming conventions
- Public API documentation is complete with examples for core functions (run, parse, match_file)
- No internal implementation types leak through public function signatures without wrapper types

## Enforcement

- Verified by: Code review checklist requiring explicit visibility justification for new public APIs
- Verified by: CI pipeline running cargo-public-api to detect unintended API surface changes
- Verified by: Rustdoc coverage checks ensuring all public items have documentation
- Violation handling: CI build fails if public API changes are detected without corresponding version bump
- Violation handling: Code review blocks merges that introduce public functions without documentation
- Violation handling: Deprecation warnings issued for 2 minor versions before removing public APIs
- Exception process: Exceptions for emergency hotfixes require tech lead approval and follow-up documentation PR
- Exception process: Breaking changes in pre-1.0 versions document migration path in CHANGELOG
- Exception process: Internal-only public APIs (pub for testing) must use #[doc(hidden)] attribute