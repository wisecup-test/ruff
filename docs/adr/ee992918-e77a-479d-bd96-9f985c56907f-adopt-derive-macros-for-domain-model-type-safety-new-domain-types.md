# Adopt Derive Macros for Domain Model Type Safety: New Domain Types

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase uses Rust's derive macro system extensively across mdtest crates (lib.rs, diagnostic.rs, parser.rs, matcher.rs) to generate trait implementations for domain types
- Standard library types (std::backtrace::BacktraceStatus, std::fmt::Display, std::ops::Deref, std::borrow::Cow, std::cmp::Ordering) and external crates (ruff_db, ruff_source_file, ruff_text_size, colored, serde) provide the foundational type system
- Domain modeling requires consistent implementations of Clone, Debug, Default, and Deserialize traits across diagnostic, parser, and matcher modules
- The pattern emerged from testing infrastructure (mdtest) that processes markdown test files, parses Python source via ruff_python_ast, and validates diagnostics with structured error handling

## Problem Statement

Manual trait implementations for domain types introduce inconsistency, maintenance burden, and potential security vulnerabilities through incorrect Clone, Debug, or serialization logic. The codebase requires a standardized approach to derive common traits that ensures type safety, reduces boilerplate, and maintains consistent behavior across diagnostic processing, parsing, and matching components.

## Decision

1. SHOULD: New domain types SHOULD derive standard traits (Clone, Debug, Default, PartialEq, Eq, Hash) unless specific business logic requires custom implementations

## Policy Block

- SHOULD New domain types SHOULD derive standard traits (Clone, Debug, Default, PartialEq, Eq, Hash) unless specific business logic requires custom implementations

In scope:
- All domain types in crates/mdtest/src/{lib.rs, diagnostic.rs, parser.rs, matcher.rs}
- Types representing diagnostics, code blocks, test suites, and matcher results
- Wrapper types around ruff_db, ruff_source_file, and ruff_text_size primitives
- Configuration and directive types requiring deserialization

Out of scope:
- Types with custom Drop implementations or resource management
- Types requiring specialized Clone behavior (e.g., reference counting, deep copy logic)
- FFI boundary types or types containing raw pointers
- Types where Debug output must be redacted for security (credentials, tokens)

Exceptions:
- EXC-001: Type contains fields that require custom formatting for security (e.g., redacting sensitive data in Debug output)
- EXC-002: Type wraps external resources (file handles, network connections) where derive(Clone) would be semantically incorrect

## Rationale

- Evidence shows consistent use of derive macros across 4 files with 90.48% confidence, indicating an established pattern rather than isolated usage
- The combination of std::fmt traits, std::ops::Deref, and serde::Deserialize demonstrates a layered approach: derive for mechanical traits, implement for domain-specific formatting
- Using ruff_db, ruff_source_file, and ruff_text_size types as foundations requires consistent trait implementations to maintain type safety across module boundaries
- Derive macros reduce attack surface by eliminating manual trait implementations that could introduce logic errors in Clone, Debug, or deserialization paths

## Consequences

Positive:
- Reduced boilerplate code and maintenance burden across diagnostic, parser, and matcher modules
- Consistent trait implementations eliminate subtle bugs in Clone, Debug, and serialization logic
- Compiler-generated implementations are verified correct and maintain type safety guarantees
- Easier onboarding for new contributors through standard Rust idioms and reduced custom code

Negative:
- Derive macros generate code that may not be optimal for all use cases, potentially impacting performance in hot paths
- Debug output from derived implementations may expose sensitive data unless explicitly controlled
- Over-reliance on derive can obscure cases where custom logic is actually needed for correctness
- Increased compile times due to macro expansion, particularly with serde derive for complex types

## Alternatives

- Manual trait implementations for all domain types with explicit logic for each trait (rejected)
  Rejected because: Increases maintenance burden, introduces inconsistency, and creates opportunities for logic errors in Clone/Debug implementations across 4+ modules
  When valid: Only for types with specific resource management or security requirements (see policy exceptions)
- Use procedural macros to generate custom trait implementations with domain-specific logic (rejected)
  Rejected because: Adds complexity and custom macro maintenance without evidence of need; standard derive macros satisfy current requirements
  When valid: If future requirements demand specialized trait implementations across many types with shared patterns
- Hybrid approach: derive for mechanical traits (Clone, Debug), implement for domain traits (Display, custom serialization) (accepted)
  When valid: This is the current pattern observed in evidence: derive for standard traits, implement std::fmt traits explicitly for error reporting

## Risks

- Derived Debug implementations may leak sensitive data (file paths, test content) in error logs or panic messages
  Mitigation: Audit all derived Debug implementations for sensitive fields; implement custom Debug with redaction where needed; add CI checks for sensitive data patterns
  Owner: Security team and module owners
- Derived Clone on large structures (test suites, diagnostic collections) may cause performance degradation in hot paths
  Mitigation: Profile clone operations in critical paths; consider Arc/Rc for shared ownership; add benchmarks for clone-heavy operations
  Owner: Performance engineering team
- Serde derive with untrusted input could enable denial-of-service through deeply nested structures or resource exhaustion
  Mitigation: Validate input size and nesting depth before deserialization; use serde attributes to enforce limits; add fuzzing for deserialization paths
  Owner: Security team

## Implementation Notes

- Start with derive(Clone, Debug, Default) for new domain types; add PartialEq, Eq, Hash only when needed for collections or comparisons
- For types requiring serde::Deserialize, use explicit #[serde()] attributes to control field names, defaults, and validation
- When wrapping ruff_db, ruff_source_file, or ruff_text_size types, use newtype pattern with #[derive(Debug, Clone)] and #[derive(Deref)] for transparent access
- Implement std::fmt::Display explicitly for types used in error messages; derive Debug for internal diagnostics
- Document any manual trait implementations with clear rationale in code comments, especially for security-sensitive types

## Continuation Context


Verify commands:
- grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l
- grep -r 'impl.*Clone\|impl.*Debug' crates/mdtest/src/ | grep -v 'derive' | wc -l
- cargo clippy -- -W clippy::missing_derive_debug -W clippy::expl_impl_clone_on_copy

Accept when:
- At least 80% of domain types in mdtest crates use derive macros for Clone and Debug traits
- Manual trait implementations are documented with explicit rationale in code comments
- CI checks pass for clippy lints related to missing derives and explicit implementations
- No sensitive data leakage detected in derived Debug output during security audit

## Enforcement

- Verified by: Automated clippy lints in CI pipeline checking for missing derives and unnecessary manual implementations
- Verified by: Code review checklist requiring justification for manual trait implementations
- Verified by: Security audit of derived Debug implementations for sensitive data exposure
- Violation handling: CI build fails if clippy lints detect missing derives on eligible types
- Violation handling: Code review blocks merge if manual implementations lack documented rationale
- Violation handling: Security team review required for any custom Debug/Clone implementations on types handling external input
- Exception process: Document exception rationale in code comments with reference to policy exception ID (EXC-001, EXC-002)
- Exception process: Obtain approval from security team for sensitive data handling exceptions
- Exception process: Add #[allow(clippy::...)] with explanation for legitimate manual implementations
- Exception process: Review exceptions quarterly to determine if pattern has changed or exception is still valid