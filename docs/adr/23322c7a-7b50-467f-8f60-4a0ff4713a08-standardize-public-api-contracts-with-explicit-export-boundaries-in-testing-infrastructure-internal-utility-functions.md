# Standardize Public API Contracts with Explicit Export Boundaries in Testing Infrastructure: Internal Utility Functions

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework requiring clear public API boundaries for test execution, parsing, and matching functionality
- Three core modules (lib.rs, parser.rs, matcher.rs) expose public functions including run, parse, files, configuration, iter, push, new, match_file, write_error, write_inconsistency, and to_code_block_backtick_offsets
- The testing infrastructure integrates with external dependencies including ruff_db, ruff_python_ast, ruff_python_trivia, ruff_source_file, colored, camino, and serde for diagnostic processing and source code analysis
- Public contract boundaries separate internal implementation details (backtrace handling, offset calculations, directive processing) from consumer-facing test execution APIs
- Environment-based configuration (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) requires stable public interfaces for external test runners and CI systems

## Problem Statement

Testing infrastructure modules expose multiple public functions without a documented contract specification, creating risk of unintended API surface expansion, breaking changes to downstream consumers, and unclear boundaries between internal utilities and stable public interfaces. The pattern shows 3 files with significant public API exposure (90.40% confidence) but lacks explicit documentation of which exports constitute the stable contract versus implementation details.

## Decision

1. MUST_NOT: Internal utility functions (offset calculations, backtrace handling, directive processing) MUST_NOT be exposed in the public API surface without explicit pub markers and stability documentation

## Policy Block

- MUST_NOT Internal utility functions (offset calculations, backtrace handling, directive processing) MUST_NOT be exposed in the public API surface without explicit pub markers and stability documentation

In scope:
- All modules in crates/mdtest/src/ with public function exports
- Test execution APIs consumed by external test runners
- Parser and matcher interfaces used by CI systems
- Configuration and diagnostic reporting functions

Out of scope:
- Internal offset calculation utilities not marked pub
- Private backtrace handling implementation details
- Internal cache layer access patterns
- Private directive processing logic

Exceptions:
- EXC-001: Experimental APIs may be exposed with unstable_ prefix for early adopter feedback

## Rationale

- Evidence shows 3 files with consistent public API patterns (run, parse, match_file, configuration) indicating intentional contract design rather than accidental exposure
- Integration with external dependencies (ruff_db, ruff_python_ast, colored, camino) requires stable boundaries to prevent cascading breaking changes
- Environment variable configuration (MDTEST_TEST_FILTER, MDTEST_GITHUB_ANNOTATIONS_FORMAT) demonstrates external consumer dependency on stable interfaces
- 90.40% pattern confidence across 3 files suggests established architectural convention worth codifying

## Consequences

Positive:
- Clear public API boundaries enable safe refactoring of internal implementation details without breaking downstream consumers
- Explicit stability guarantees reduce integration risk for external test runners and CI systems
- Documented contract separation improves maintainability by distinguishing stable interfaces from internal utilities
- Trait-based abstractions for error reporting enable flexible output formatting without core logic changes

Negative:
- Additional documentation overhead for maintaining stability guarantees across public API surface
- Potential rigidity in API evolution if too many functions are marked stable prematurely
- Increased complexity in distinguishing between stable public contracts and experimental utilities
- May require breaking changes to hide currently-public internal utilities that should not be part of stable contract

## Alternatives

- Expose all functions as public and rely on semantic versioning for breaking changes (rejected)
  Rejected because: Creates excessive API surface area and increases risk of unintended breaking changes to internal utilities that consumers may depend on
  When valid: Only appropriate for internal-only crates with no external consumers
- Use separate public facade crate with minimal API surface and keep implementation crate private (deferred)
  Rejected because: Adds architectural complexity and maintenance overhead; may be considered if API surface grows significantly
  When valid: When public API surface exceeds 20+ functions or requires independent versioning from implementation
- Mark all APIs as unstable and require consumers to pin exact versions (rejected)
  Rejected because: Prevents ecosystem adoption and creates maintenance burden for all downstream consumers
  When valid: Only during initial prototype phase before first stable release

## Risks

- Existing consumers may depend on currently-public internal utilities that should be hidden
  Mitigation: Audit existing usage with cargo-semver-checks and provide deprecation warnings before hiding APIs
  Owner: mdtest maintainers
- Overly restrictive API boundaries may force consumers to duplicate internal logic
  Mitigation: Gather consumer feedback during proposal phase and expose additional utilities if justified by use cases
  Owner: engineering team
- Integration with evolving ruff_db and ruff_python_ast APIs may require breaking changes to public contracts
  Mitigation: Use adapter pattern to isolate external dependency changes from public API surface
  Owner: engineering team

## Implementation Notes

- Audit all pub functions in lib.rs, parser.rs, and matcher.rs to classify as stable-contract vs internal-utility
- Add #[doc(hidden)] or pub(crate) visibility to internal utilities not intended for external consumption
- Document stability guarantees in rustdoc comments using @stability annotations for all public APIs
- Implement trait-based abstractions for write_error and write_inconsistency to decouple formatting from logic
- Add cargo-semver-checks to CI pipeline to detect unintended breaking changes to public API surface

## Continuation Context


Verify commands:
- cargo doc --no-deps --open && grep -r 'pub fn' crates/mdtest/src/ | wc -l
- cargo semver-checks check-release
- rg 'pub fn (run|parse|match_file|configuration)' crates/mdtest/src/

Accept when:
- All public functions in mdtest crate have documented stability guarantees in rustdoc comments
- cargo semver-checks passes without detecting unintended breaking changes
- Internal utility functions use pub(crate) or #[doc(hidden)] to prevent external dependency

## Enforcement

- Verified by: cargo semver-checks in CI pipeline on pull requests
- Verified by: Code review checklist requiring stability documentation for new public functions
- Verified by: Automated rustdoc generation verifying all pub items have documentation
- Violation handling: CI build fails if cargo semver-checks detects breaking changes without major version bump
- Violation handling: Pull requests adding pub functions without stability docs are blocked until documented
- Violation handling: Quarterly API surface audits identify and remediate undocumented public exports
- Exception process: Maintainer approval required for experimental APIs with unstable_ prefix
- Exception process: Document exception rationale and deprecation timeline in ADR amendments
- Exception process: Review exceptions quarterly to promote to stable or remove from public API