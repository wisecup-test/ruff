# Standardize Core Library Dependencies for Public API Modules: Public Modules Use

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a testing framework that processes markdown files containing Python code blocks, requiring integration with multiple Ruff ecosystem libraries for parsing, diagnostics, and source file handling
- Public API modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) consistently import a stable set of core dependencies including ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, and standard library components
- The pattern emerged across 4 files with 90.48% confidence, indicating deliberate architectural consistency in dependency selection for public-facing interfaces
- External API consumers require predictable, stable interfaces built on well-tested core libraries rather than ad-hoc or experimental dependencies

## Problem Statement

Public API modules in the mdtest crate must maintain consistent dependency patterns to ensure stability, predictability, and maintainability for external consumers. Without standardized core library usage, API surfaces become fragmented, increasing integration complexity and reducing reliability.

## Decision

1. MUST: Public API modules MUST use standard library types (std::ops::Range, std::borrow::Cow, std::fmt) for core data structures and formatting

## Policy Block

- MUST Public API modules MUST use standard library types (std::ops::Range, std::borrow::Cow, std::fmt) for core data structures and formatting

In scope:
- All modules in crates/mdtest/src/ that expose public APIs (pub mod, pub fn, pub struct)
- Modules handling diagnostics, parsing, matching, and test execution
- Integration points with the Ruff ecosystem (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia)

Out of scope:
- Internal implementation modules not exposed in public APIs
- Test-only modules and fixtures
- Build scripts and tooling configuration

## Rationale

- The ruff_db family of libraries provides battle-tested abstractions for file system operations, diagnostics, and source code handling that are already standardized across the Ruff ecosystem
- Using ruff_text_size::TextRange and ruff_source_file::OneIndexed ensures consistent offset and line number handling across all diagnostic and parsing operations, preventing off-by-one errors
- Standard library types (std::ops::Range, std::borrow::Cow) provide zero-cost abstractions with well-understood semantics, reducing cognitive load for API consumers
- The 90.48% confidence across 4 files demonstrates that this pattern is already established and working effectively in production code

## Consequences

Positive:
- API consumers can rely on consistent types and interfaces across all public modules, reducing integration complexity
- Diagnostic handling, source file operations, and text range calculations use proven, well-tested libraries from the Ruff ecosystem
- Standard library usage minimizes external dependencies and compilation overhead for API consumers
- Consistent use of camino::Utf8Path prevents UTF-8 encoding issues in cross-platform path handling

Negative:
- Tight coupling to the Ruff ecosystem libraries (ruff_db, ruff_source_file, ruff_text_size) makes it difficult to use mdtest outside the Ruff project
- Adding new core dependencies requires updating all public API modules to maintain consistency
- Developers must learn Ruff-specific abstractions (OneIndexed, TextRange) rather than using only standard library types
- The colored crate adds a dependency for terminal formatting that may not be needed in all deployment contexts

## Alternatives

- Use only standard library types and avoid Ruff ecosystem dependencies (rejected)
  Rejected because: Would require reimplementing diagnostic handling, source file indexing, and text range operations that are already proven in the Ruff ecosystem, increasing maintenance burden and bug risk
  When valid: When building a standalone testing framework not integrated with the Ruff toolchain
- Allow each module to choose its own dependencies based on specific needs (rejected)
  Rejected because: Creates fragmented APIs with inconsistent types, forcing consumers to convert between different representations and increasing integration complexity
  When valid: When modules have truly independent concerns with no shared data structures or interfaces
- Create abstraction layers to hide Ruff-specific dependencies from public APIs (deferred)
  Rejected because: Would add indirection and wrapper types without clear benefit given that mdtest is designed specifically for the Ruff ecosystem
  When valid: If mdtest needs to support multiple backend implementations or be used outside the Ruff project

## Risks

- Breaking changes in ruff_db, ruff_source_file, or ruff_text_size APIs propagate to all public modules simultaneously
  Mitigation: Pin dependency versions and coordinate updates across all modules in a single PR with comprehensive testing
  Owner: engineering team
- New public API modules may inadvertently use incompatible or inconsistent dependencies
  Mitigation: Implement CI checks to verify that public modules only import approved core libraries, and document the standard dependency set in CONTRIBUTING.md
  Owner: engineering team
- Dependency bloat if additional core libraries are added without careful review
  Mitigation: Require architectural review for any new core dependency additions to public API modules, with explicit justification for why existing libraries are insufficient
  Owner: engineering team

## Implementation Notes

- Create a shared prelude module (e.g., crates/mdtest/src/prelude.rs) that re-exports the standard core dependencies for public API modules
- Document the approved core library set in the crate-level documentation with examples of correct usage patterns
- When adding new public API modules, copy the import structure from existing modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) as a template
- Use cargo-deny or similar tooling to enforce that public modules do not import unapproved dependencies

## Continuation Context


Verify commands:
- grep -r 'use ruff_db' crates/mdtest/src/*.rs | grep -E '(lib|diagnostic|parser|matcher)\.rs'
- grep -r 'use ruff_source_file::OneIndexed' crates/mdtest/src/*.rs
- grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/*.rs
- cargo tree -p mdtest --edges normal | grep -E '(ruff_db|ruff_source_file|ruff_text_size)'

Accept when:
- All public API modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import ruff_db, ruff_source_file, and ruff_text_size
- grep commands successfully identify the required imports in all four core public API files
- cargo tree confirms that mdtest depends on the specified Ruff ecosystem libraries

## Enforcement

- Verified by: CI pipeline checks using grep patterns to verify required imports in public API modules
- Verified by: Code review checklist requiring verification of core dependency usage in new public modules
- Verified by: cargo-deny configuration to prevent unapproved dependencies in public API surface
- Violation handling: CI build fails if public API modules import dependencies outside the approved core library set
- Violation handling: Pull requests adding new dependencies to public modules require architectural review and explicit ADR update
- Violation handling: Existing violations must be remediated within one release cycle or granted explicit exception
- Exception process: Submit exception request documenting why approved core libraries are insufficient for the specific use case
- Exception process: Architectural review team evaluates whether the new dependency should be added to the core set or if the module should be restructured
- Exception process: Approved exceptions are documented in this ADR's policy_exceptions section with clear scope and expiration criteria