# Standardize Rust Type Import Patterns for Secure Data Modeling: Data Structures Handling

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase demonstrates consistent use of explicit Rust standard library type imports (std::backtrace::BacktraceStatus, std::fmt::{Display, Write}, std::ops::{Deref, Range}, std::borrow::Cow, std::cmp::Ordering) across multiple modules in the mdtest crate
- Type-safe data modeling is enforced through structured imports from external crates including ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, and serde
- The pattern appears in security-sensitive contexts involving input validation, diagnostic handling, parser implementation, and matcher logic where type safety prevents common vulnerabilities
- Derive macros (Clone, Debug, Default, Deserialize) are consistently applied to data structures, establishing a uniform approach to type behavior and serialization safety

## Problem Statement

Without standardized type import patterns and explicit type constraints, Rust codebases risk introducing memory safety issues, type confusion vulnerabilities, and inconsistent data validation across module boundaries, particularly in security-sensitive operations involving external input parsing and diagnostic handling.

## Decision

1. MUST: Data structures handling external input MUST derive standard traits (Clone, Debug, Default) and MUST use serde::Deserialize for deserialization with type validation

## Policy Block

- MUST Data structures handling external input MUST derive standard traits (Clone, Debug, Default) and MUST use serde::Deserialize for deserialization with type validation

In scope:
- All modules in the mdtest crate performing parsing, validation, or diagnostic operations
- Data structures that deserialize external configuration or test specifications
- Type definitions used in public API contracts and boundaries
- Error handling and diagnostic reporting code paths

Out of scope:
- Internal helper functions with purely local scope
- Test-only code that does not process external input
- Generated code from macros where import patterns are controlled by the generator

## Rationale

- The evidence shows 4 files with 90.48% confidence exhibiting consistent explicit type import patterns, particularly in security-sensitive contexts (lib.rs, diagnostic.rs, parser.rs, matcher.rs)
- Rust's type system provides compile-time guarantees against memory safety vulnerabilities, but only when types are used explicitly and consistently across module boundaries
- The pattern correlates with the data.modeling.style facet, indicating architectural intent to enforce type safety through structured imports rather than implicit type resolution
- External crate dependencies (ruff_db, ruff_source_file, serde) are imported with specific type paths, establishing clear dependency boundaries and preventing transitive type pollution

## Consequences

Positive:
- Compile-time prevention of type confusion vulnerabilities through explicit type constraints
- Improved code readability and maintainability by making type dependencies explicit at module boundaries
- Reduced risk of memory safety issues through consistent use of Rust's ownership types (Cow, Range, Deref)
- Enhanced IDE support and refactoring safety due to explicit import declarations

Negative:
- Increased verbosity in import declarations compared to glob imports or implicit type resolution
- Potential for import declaration drift if not enforced through automated tooling
- Learning curve for developers unfamiliar with Rust's explicit import conventions
- Additional maintenance burden when refactoring type hierarchies across multiple modules

## Alternatives

- Use glob imports (use module::*) to reduce import declaration verbosity (rejected)
  Rejected because: Glob imports obscure type dependencies and increase risk of type confusion in security-sensitive code paths, contradicting the observed pattern of explicit imports in validation and parsing modules
  When valid: Only in test modules with purely local scope and no external input processing
- Rely on type inference without explicit imports for standard library types (rejected)
  Rejected because: Type inference without explicit imports reduces code clarity and makes dependency analysis difficult, particularly for security audits and refactoring operations
  When valid: Never valid for types involved in input validation or external API boundaries
- Use prelude modules to provide common type imports automatically (deferred)
  When valid: Could be considered for internal utility types that are universally used across all modules, but requires careful scoping to avoid hiding security-relevant type dependencies

## Risks

- Inconsistent application of explicit import patterns across different modules or crates could create security gaps at module boundaries
  Mitigation: Implement clippy lints and CI checks to enforce explicit import patterns for security-sensitive types, with automated detection of glob imports in validation code
  Owner: engineering team
- New developers may introduce implicit type usage or glob imports without understanding the security implications
  Mitigation: Document the rationale for explicit imports in contribution guidelines and provide code review checklists specifically for type import patterns
  Owner: engineering team
- Refactoring type hierarchies could require widespread import declaration updates across many modules
  Mitigation: Use rust-analyzer and automated refactoring tools to update import declarations atomically, and maintain comprehensive test coverage to catch type-related regressions
  Owner: engineering team

## Implementation Notes

- Configure clippy with pedantic lints enabled, specifically targeting wildcard_imports and explicit_iter_loop to enforce explicit type usage
- Establish a module template that includes standard type imports for common security-sensitive operations (std::fmt, std::ops, std::borrow)
- Use rust-analyzer's import organization features to maintain consistent import ordering: std library first, external crates second, internal modules third
- Document the specific derive macro combinations (Clone, Debug, Default, Deserialize) that should be applied to data structures handling external input

## Continuation Context


Verify commands:
- grep -r 'use.*::\*' crates/mdtest/src/ | grep -v 'test' | wc -l | awk '{if ($1 == 0) print "PASS: No glob imports in production code"; else print "FAIL: Found " $1 " glob imports"}'
- cargo clippy -- -W clippy::wildcard_imports -D warnings 2>&1 | grep -q 'warning\|error' && echo 'FAIL: Clippy warnings found' || echo 'PASS: No wildcard import warnings'
- grep -r 'derive.*Deserialize' crates/mdtest/src/ | wc -l | awk '{if ($1 >= 3) print "PASS: Found " $1 " Deserialize derives"; else print "FAIL: Insufficient Deserialize usage"}'

Accept when:
- All modules in crates/mdtest/src/ use explicit type imports (no glob imports) for std::fmt, std::ops, std::borrow, and external crate types
- Clippy lints for wildcard_imports pass without warnings in production code paths
- Data structures handling external input consistently derive Debug, Clone, and Deserialize traits

## Enforcement

- Verified by: Automated clippy lints in CI pipeline checking for wildcard imports and explicit type usage
- Verified by: Code review checklist requiring verification of explicit imports in security-sensitive modules
- Verified by: Periodic security audits examining type import patterns at module boundaries
- Violation handling: CI pipeline fails on clippy warnings related to wildcard imports in production code
- Violation handling: Code review blocks merge requests that introduce glob imports in validation or parsing modules
- Violation handling: Security audit findings trigger immediate remediation tickets with high priority
- Exception process: Exception requests must document the specific security analysis justifying deviation from explicit imports
- Exception process: Exceptions require approval from both a senior Rust engineer and a security reviewer
- Exception process: Approved exceptions must be documented in code comments with rationale and expiration review date