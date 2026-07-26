# Standardize Core Library Imports for Domain Model Construction: Diagnostic Domain Models

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a testing framework that requires consistent domain modeling patterns across lib.rs, diagnostic.rs, parser.rs, and matcher.rs modules
- Core Rust standard library types (std::backtrace, std::fmt, std::ops, std::borrow, std::cmp, std::sync) are imported consistently across 4 files with 90.48% confidence
- External dependencies (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, camino, colored, serde) form the foundation for diagnostic and parsing domain models
- The pattern emerged from the need to handle text ranges, diagnostics, file paths, and formatting operations uniformly across the testing framework's domain layer

## Problem Statement

The mdtest testing framework requires a stable, predictable set of core library imports to construct domain models for diagnostics, parsing, and test execution. Without standardized imports, domain model construction becomes inconsistent, leading to fragmented type usage, duplicated abstractions, and increased cognitive load when navigating between modules that handle text ranges, file operations, and diagnostic reporting.

## Decision

1. MUST: Diagnostic domain models MUST import ruff_db::diagnostic::Diagnostic, ruff_source_file::OneIndexed, and ruff_text_size::TextRange for position tracking

## Policy Block

- MUST Diagnostic domain models MUST import ruff_db::diagnostic::Diagnostic, ruff_source_file::OneIndexed, and ruff_text_size::TextRange for position tracking

## Rationale

- Evidence shows consistent import patterns across 4 files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) with 90.48% significance, indicating an established convention
- The ruff_* family of crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast) provides specialized domain primitives for Python source code analysis that are reused across modules
- Using camino::Utf8Path instead of std::path::Path enforces UTF-8 validity at compile time, preventing runtime encoding errors in diagnostic reporting
- The combination of std::ops::Range, ruff_text_size::TextRange, and ruff_source_file::OneIndexed creates a coherent type system for position-based operations observable in all four modules

## Consequences

Positive:
- Developers gain predictable import patterns when creating new domain models, reducing cognitive load and onboarding time
- Type-level guarantees (UTF-8 paths, indexed positions) prevent entire classes of runtime errors in diagnostic reporting
- Consistent use of ruff_* primitives enables seamless integration with the broader Ruff ecosystem for Python analysis
- Standardized formatting imports (colored::Colorize, std::fmt) ensure uniform diagnostic output across all modules

Negative:
- Tight coupling to the ruff_* crate family creates migration costs if the underlying libraries change APIs or are deprecated
- The camino crate adds an external dependency where std::path could suffice, increasing the dependency tree size
- Mandatory imports may include unused types in some modules, slightly increasing compilation time and binary size
- New contributors must learn both standard library types and domain-specific ruff_* abstractions simultaneously

## Alternatives

- Use std::path::Path exclusively and handle UTF-8 validation at runtime (rejected)
  Rejected because: Runtime validation increases error handling complexity and loses compile-time safety guarantees that camino::Utf8Path provides for diagnostic file paths
  When valid: In systems where non-UTF-8 paths are common and must be supported
- Create internal wrapper types around std::ops::Range instead of importing ruff_text_size::TextRange (rejected)
  Rejected because: Duplicates existing well-tested abstractions and breaks interoperability with the ruff_db diagnostic system already in use
  When valid: When building a standalone system with no dependency on the Ruff ecosystem
- Allow each module to choose its own import strategy without standardization (rejected)
  Rejected because: Evidence shows 4 files already converged on consistent patterns; divergence would fragment the domain model and increase maintenance burden
  When valid: In early prototyping phases before domain patterns stabilize

## Risks

- Breaking changes in ruff_* crates (ruff_db, ruff_source_file, ruff_text_size) could require widespread refactoring across all domain models
  Mitigation: Pin ruff_* dependencies to specific minor versions and allocate dedicated time for coordinated upgrades; monitor ruff project changelogs for deprecation notices
  Owner: engineering team
- Over-standardization may force inappropriate abstractions into modules where simpler types would suffice
  Mitigation: Apply MUST rules only to core domain models (diagnostics, parsing, matching); use SHOULD/MAY for peripheral modules; review import necessity during code review
  Owner: engineering team
- New team members may struggle to understand the distinction between std::ops::Range and ruff_text_size::TextRange
  Mitigation: Document the semantic difference (byte offsets vs. source positions) in module-level comments; provide examples in onboarding materials
  Owner: engineering team

## Implementation Notes

- When creating new domain models in the mdtest crate, start by copying the import block from diagnostic.rs as a template, then remove unused imports
- Use ruff_text_size::TextRange for source code positions and std::ops::Range for generic indexing operations; the former integrates with ruff_db diagnostics
- Import camino::Utf8Path for all file path parameters in public APIs to enforce UTF-8 validity; convert to std::path::Path only at OS boundaries
- Apply #[derive(Clone, Debug)] to all domain model structs; add serde::Deserialize only when configuration parsing or serialization is required

## Continuation Context


Verify commands:
- grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l
- grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
- cargo build --package mdtest 2>&1 | grep -c 'unused import' || echo 0

Accept when:
- All domain model files (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import camino::Utf8Path for file path handling
- Diagnostic-related modules import ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange
- No unused import warnings appear in cargo build output for the mdtest package

## Enforcement

- Verified by: Code review checklist verifying import consistency in new domain model modules
- Verified by: CI pipeline runs cargo clippy to detect unused imports and non-idiomatic patterns
- Verified by: Automated grep-based checks in CI verify presence of required imports in diagnostic and parser modules
- Violation handling: Pull requests introducing domain models without required imports (R-55-001, R-55-002, R-55-003) are blocked until corrected
- Violation handling: Clippy warnings for unused imports must be resolved before merge
- Violation handling: Violations of SHOULD rules trigger review comments but do not block merge if justified
- Exception process: Exceptions to MUST rules require architectural review and documentation in module-level comments explaining the rationale
- Exception process: Temporary exceptions during refactoring are permitted with a tracked issue and timeline for resolution
- Exception process: Exceptions for SHOULD/MAY rules require only code review approval with inline justification