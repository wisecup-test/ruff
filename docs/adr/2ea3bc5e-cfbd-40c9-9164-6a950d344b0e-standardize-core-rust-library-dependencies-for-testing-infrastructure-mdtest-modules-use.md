# Standardize Core Rust Library Dependencies for Testing Infrastructure: Mdtest Modules Use

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is active for all Rust modules within the mdtest crate and applies to all library dependency declarations in testing infrastructure components.

## Context

- The mdtest crate implements a markdown-based testing framework requiring diagnostic reporting, source file parsing, and text manipulation capabilities across multiple modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs)
- Testing infrastructure demands consistent handling of text ranges, file paths, error formatting, and diagnostic output across 4 core modules with 90.48% pattern consistency
- The codebase integrates with the ruff ecosystem (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia) requiring compatible type systems and abstractions
- Standard library facilities (std::backtrace, std::fmt, std::ops, std::borrow, std::cmp, std::sync) provide foundational capabilities while external crates (camino, colored, serde) add specialized functionality
- The pattern emerged from the need to maintain consistent diagnostic formatting, path handling, and text processing across test execution, parsing, matching, and error reporting workflows

## Problem Statement

Testing infrastructure modules require coordinated library dependencies to ensure consistent type representations, error handling, and diagnostic formatting across parsing, matching, execution, and reporting workflows, while maintaining compatibility with the ruff ecosystem's type system and avoiding dependency fragmentation that would complicate maintenance and integration.

## Decision

1. MUST: All mdtest modules MUST use ruff_db types (ruff_db::Db, ruff_db::files::File, ruff_db::diagnostic::Diagnostic) for database and file system abstractions

## Policy Block

- MUST All mdtest modules MUST use ruff_db types (ruff_db::Db, ruff_db::files::File, ruff_db::diagnostic::Diagnostic) for database and file system abstractions

In scope:
- All modules within the crates/mdtest/src/ directory
- Diagnostic formatting and error reporting code
- Test file parsing and code block extraction logic
- Pattern matching and snapshot comparison workflows
- Integration points with ruff_db and ruff ecosystem types

Out of scope:
- External crates outside the mdtest testing infrastructure
- End-user test files written in markdown format
- Runtime Python code executed during test validation
- Build scripts and tooling configuration

Exceptions:
- EXC-001: A module requires std::path::Path for FFI boundaries or OS-level system calls where UTF-8 guarantees cannot be maintained
- EXC-002: Alternative text range representations are required for interoperability with external tools that do not use ruff_text_size types

## Rationale

- The ruff ecosystem provides a cohesive type system for Python source analysis (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast) that ensures consistent representation of files, diagnostics, and text ranges across all 4 detected modules
- Using camino::Utf8Path instead of std::path::Path enforces UTF-8 validity at the type level, preventing encoding errors in test file paths and diagnostic output where UTF-8 is a fundamental assumption
- The colored crate provides cross-platform terminal colorization appearing in lib.rs and matcher.rs for diagnostic output, improving developer experience during test failures
- Standard library types (std::backtrace, std::fmt, std::ops, std::borrow, std::cmp, std::sync) provide zero-cost abstractions for error handling, formatting, and synchronization primitives observed across all modules with 90.48% consistency

## Consequences

Positive:
- Type-level guarantees prevent common errors such as text range mismatches, path encoding issues, and diagnostic format inconsistencies across module boundaries
- Integration with ruff ecosystem types enables seamless interoperability with existing Python analysis infrastructure and tooling
- Consistent dependency usage across 4 modules reduces cognitive load for maintainers and simplifies onboarding for contributors
- UTF-8 path enforcement via camino eliminates an entire class of encoding bugs in test file handling and diagnostic reporting

Negative:
- Tight coupling to ruff ecosystem types creates migration costs if the underlying ruff libraries change APIs or are deprecated
- Additional external dependencies (camino, colored, serde) increase compilation time and dependency tree complexity compared to std-only solutions
- Type conversions at boundaries with external tools not using ruff types introduce runtime overhead and potential error handling complexity
- UTF-8 path enforcement via camino may require explicit handling for edge cases on systems with non-UTF-8 filesystem encodings

## Alternatives

- Use only standard library types (std::path::Path, std::ops::Range) without external dependencies for path and range handling (rejected)
  Rejected because: Standard library types lack UTF-8 guarantees for paths and do not integrate with ruff ecosystem's type system, requiring extensive conversion code and losing type-level safety guarantees observed in the current implementation
  When valid: Valid only for standalone tools with no ruff ecosystem integration requirements and explicit non-UTF-8 path handling needs
- Create custom abstraction layer wrapping both std and ruff types to decouple from ruff ecosystem dependencies (rejected)
  Rejected because: Adds maintenance burden of maintaining conversion layers and loses direct interoperability with ruff_db and ruff_python_ast types that are fundamental to the testing infrastructure's integration with Python analysis
  When valid: Valid if mdtest needs to support multiple backend analysis frameworks beyond ruff, which is not evidenced in the current codebase
- Use anyhow or thiserror for error handling instead of std::backtrace directly (deferred)
  When valid: Could be adopted if error handling patterns become more complex and require structured error types with context chains beyond current backtrace usage

## Risks

- Breaking changes in ruff ecosystem crates (ruff_db, ruff_source_file, ruff_text_size) could require coordinated updates across all 4 mdtest modules
  Mitigation: Pin ruff dependency versions in Cargo.toml and establish integration testing that validates compatibility before upgrading ruff ecosystem dependencies
  Owner: mdtest maintainers
- UTF-8 path enforcement via camino may fail on systems with legacy non-UTF-8 filesystem encodings, causing test execution failures
  Mitigation: Document UTF-8 requirement in system prerequisites and provide clear error messages with conversion guidance when non-UTF-8 paths are encountered
  Owner: engineering team
- Dependency tree growth from external crates (camino, colored, serde, ruff_*) increases build times and potential supply chain exposure
  Mitigation: Regularly audit dependencies using cargo-audit, minimize feature flags to reduce transitive dependencies, and document security review process for dependency updates
  Owner: security and build infrastructure team

## Implementation Notes

- Import ruff_db types at module boundaries: use ruff_db::Db, ruff_db::files::File, ruff_db::diagnostic::Diagnostic for all file and diagnostic operations
- Replace std::path::Path with camino::Utf8Path in function signatures and struct fields; use .try_into() or Utf8Path::from_path() with explicit error handling at system boundaries
- Apply colored::Colorize trait to diagnostic strings before terminal output; ensure colorization is disabled when output is redirected to non-TTY destinations
- Use ruff_text_size::TextRange and ruff_source_file::OneIndexed for all text position tracking; convert to/from byte offsets only at parser boundaries using documented conversion functions
- Derive serde::Deserialize on configuration structs to enable declarative test directives; use #[serde(rename_all = "kebab-case")] for consistent YAML/TOML field naming

## Continuation Context


Verify commands:
- grep -r 'use std::path::Path' crates/mdtest/src/ | grep -v 'Utf8Path' && echo 'FAIL: Found std::path::Path usage' || echo 'PASS: No direct std::path::Path usage'
- grep -r 'use ruff_db::' crates/mdtest/src/ && echo 'PASS: ruff_db imports found' || echo 'FAIL: Missing ruff_db imports'
- grep -r 'use camino::Utf8Path' crates/mdtest/src/ && echo 'PASS: camino::Utf8Path usage found' || echo 'FAIL: Missing camino usage'
- cargo tree -p mdtest | grep -E '(ruff_db|ruff_source_file|ruff_text_size|camino|colored|serde)' && echo 'PASS: Required dependencies present' || echo 'FAIL: Missing required dependencies'

Accept when:
- All modules in crates/mdtest/src/ use ruff_db types for file and diagnostic abstractions with no direct std::path::Path usage except at documented FFI boundaries
- Text range operations consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed across parsing, matching, and diagnostic modules
- File path handling uses camino::Utf8Path throughout with explicit error handling for non-UTF-8 paths at system boundaries
- Cargo.toml declares all required dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) with pinned versions

## Enforcement

- Verified by: Automated CI checks running grep-based verification commands on every pull request
- Verified by: Cargo clippy lints configured to warn on std::path::Path usage in mdtest modules
- Verified by: Code review checklist requiring verification of ruff ecosystem type usage in new modules
- Verified by: Integration tests validating type compatibility across module boundaries
- Violation handling: CI pipeline fails if verification commands detect std::path::Path usage without documented exception
- Violation handling: Pull requests introducing non-compliant dependencies are blocked until architectural review
- Violation handling: Existing violations are tracked as technical debt items with prioritized remediation plan
- Violation handling: Quarterly dependency audits identify and address drift from standardized library usage
- Exception process: Submit exception request documenting specific FFI or system boundary requiring non-standard types
- Exception process: Architecture review evaluates exception against policy scope and alternative approaches
- Exception process: Approved exceptions are documented in module-level comments with ADR reference and conversion strategy
- Exception process: Exceptions are reviewed annually to determine if underlying constraints have changed