# Standardize std::ops and std::fmt Imports for Testing Mock Infrastructure: Diagnostic Formatting Implementations

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework that requires extensive use of Rust standard library types for range manipulation, formatting, and trait implementations
- Testing infrastructure across lib.rs, diagnostic.rs, parser.rs, and matcher.rs consistently imports std::ops (Range, Deref) and std::fmt (Display, Write, Formatter) for diagnostic rendering and test result formatting
- The codebase integrates with ruff_db, ruff_source_file, and ruff_text_size libraries which expose TextRange and diagnostic types requiring standard trait implementations
- Diagnostic output and snapshot testing require precise control over text formatting, range operations, and display implementations for error reporting and test validation

## Problem Statement

Testing infrastructure requires consistent patterns for importing and using Rust standard library types to ensure reliable diagnostic formatting, range manipulation, and trait implementations across the testing framework, particularly when integrating with external diagnostic and source file libraries.

## Decision

1. MUST: Diagnostic formatting implementations MUST import std::fmt::Display and std::fmt::Write for custom error and test result rendering

## Policy Block

- MUST Diagnostic formatting implementations MUST import std::fmt::Display and std::fmt::Write for custom error and test result rendering

In scope:
- All modules within the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs)
- Testing infrastructure that integrates with ruff_db diagnostic types
- Snapshot testing and inline test result formatting code
- Diagnostic rendering and error reporting implementations

Out of scope:
- Production runtime code outside testing infrastructure
- External library implementations (ruff_db, ruff_source_file, ruff_text_size)
- Build scripts and configuration files
- Documentation and example code

## Rationale

- The pattern emerges from 4 files with 90.48% confidence, demonstrating consistent use of std::ops and std::fmt imports across the testing infrastructure
- Integration with ruff_db diagnostic types requires standard trait implementations (Display, Deref, Range) to maintain compatibility with external libraries
- Diagnostic formatting and test result rendering demand precise control over text output, necessitating direct use of std::fmt types rather than higher-level abstractions
- The use of std::borrow::Cow and std::cmp::Ordering indicates performance-conscious design for zero-copy operations and custom comparison logic in test matching

## Consequences

Positive:
- Consistent import patterns across testing modules improve code readability and maintainability
- Direct use of standard library types ensures compatibility with external diagnostic and source file libraries
- Zero-copy string handling with Cow reduces memory allocations in test execution paths
- Standard trait implementations enable seamless integration with Rust ecosystem tooling and error reporting

Negative:
- Explicit imports increase boilerplate in module headers, particularly for std::fmt types
- Direct dependency on standard library types couples testing infrastructure to specific Rust standard library APIs
- Custom trait implementations require ongoing maintenance when standard library APIs evolve
- Multiple import statements may obscure the primary dependencies of testing modules

## Alternatives

- Use prelude imports or glob imports (use std::ops::*, use std::fmt::*) to reduce import boilerplate (rejected)
  Rejected because: Glob imports obscure which specific types are used and can lead to naming conflicts, reducing code clarity in testing infrastructure where precision is critical
  When valid: In rapid prototyping or internal utility modules where explicit imports are not required for maintainability
- Create wrapper types or facade modules to abstract standard library dependencies (rejected)
  Rejected because: Additional abstraction layers would add complexity without clear benefit, as standard library types are stable and well-understood by Rust developers
  When valid: When isolating testing infrastructure from standard library changes or when targeting multiple Rust versions with incompatible APIs
- Use derive macros exclusively for trait implementations instead of manual implementations (deferred)
  Rejected because: Not applicable for all cases; custom Display and formatting logic requires manual implementations for diagnostic-specific output
  When valid: For simple data structures where derived implementations provide sufficient functionality

## Risks

- Standard library API changes in future Rust versions could require updates across all testing modules
  Mitigation: Monitor Rust edition changes and maintain comprehensive test coverage to detect API breakage early
  Owner: engineering team
- Inconsistent import patterns may emerge as new testing modules are added, fragmenting the codebase
  Mitigation: Establish linting rules and code review guidelines to enforce consistent import patterns across testing infrastructure
  Owner: engineering team
- Performance overhead from custom trait implementations may impact test execution time at scale
  Mitigation: Profile test execution and optimize hot paths, leveraging Cow for zero-copy operations where applicable
  Owner: engineering team

## Implementation Notes

- Import std::ops::Range and std::ops::Deref at the module level when working with diagnostic ranges or wrapper types
- Import std::fmt::{Display, Write, Formatter} together when implementing custom formatting for test diagnostics
- Use std::borrow::Cow for diagnostic messages that may be either owned or borrowed to minimize allocations
- Consider importing std::backtrace::BacktraceStatus in test failure paths for enhanced debugging information

## Continuation Context


Verify commands:
- grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l
- grep -r 'use std::fmt::{.*Display' crates/mdtest/src/ | wc -l
- cargo clippy --package mdtest -- -D warnings

Accept when:
- All testing modules in mdtest crate consistently import std::ops and std::fmt types according to the rules
- Clippy passes without warnings related to unused imports or missing trait implementations
- Diagnostic formatting and test result rendering functions correctly with standard trait implementations

## Enforcement

- Verified by: Automated CI checks using cargo clippy to detect missing or inconsistent imports
- Verified by: Code review process verifying adherence to import patterns in new testing modules
- Verified by: Periodic audits of testing infrastructure to ensure consistency across modules
- Violation handling: CI pipeline fails on clippy warnings related to import patterns or trait implementations
- Violation handling: Code review feedback requests corrections to import statements before merge approval
- Violation handling: Refactoring tasks created for existing violations discovered during audits
- Exception process: Document rationale for alternative import patterns in module-level comments
- Exception process: Obtain approval from testing infrastructure maintainers for deviations
- Exception process: Record exceptions in ADR updates or supplementary documentation