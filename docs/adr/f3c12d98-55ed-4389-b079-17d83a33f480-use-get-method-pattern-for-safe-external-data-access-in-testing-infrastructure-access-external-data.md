# Use .get() Method Pattern for Safe External Data Access in Testing Infrastructure: Access External Data

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The mdtest crate implements a markdown-based testing framework that parses test files, extracts code blocks, and validates diagnostic outputs against expected snapshots
- Test execution requires safe access to external data structures including code blocks indexed by position, directive configurations by key, and file references by index
- The codebase uses Rust's Option-returning .get() methods consistently across lib.rs, parser.rs, and matcher.rs to handle potentially missing data without panicking
- External clients (test runners, snapshot validators, diagnostic matchers) must handle cases where requested data may not exist due to incomplete test definitions or parsing failures

## Problem Statement

Testing infrastructure must safely access external data structures (code blocks, directives, file references) that may be incomplete or missing, while providing clear error handling paths for test validation and diagnostic matching without causing runtime panics that would abort the entire test suite.

## Decision

1. MUST: All access to external data collections (code blocks, directives, files) MUST use the .get() method pattern that returns Option types rather than direct indexing

## Policy Block

- MUST All access to external data collections (code blocks, directives, files) MUST use the .get() method pattern that returns Option types rather than direct indexing

In scope:
- Code block access by index in test file structures
- Directive lookup by key in configuration maps
- File reference access by index in test suite collections
- Diagnostic filtering and matching operations
- Snapshot validation and inline snapshot updates

Out of scope:
- Internal data structures guaranteed to be populated during initialization
- Standard library collections used for temporary computation
- Data structures with compile-time size guarantees
- Access patterns within single-function scope where existence is proven

Exceptions:
- EX-001: Data structure is proven non-empty through prior validation in the same function scope

## Rationale

- Evidence shows consistent use of .get() across three core modules (lib.rs, parser.rs, matcher.rs) accessing test_file.code_blocks.get(index + 1), self.suite.files.get(current_file_index.into()), and self.directives.get(&directive)
- The pattern appears in boundary-crossing code where external test definitions may be incomplete, malformed, or reference non-existent elements
- Option-returning access enables graceful degradation in test validation rather than aborting the entire test suite on first missing element
- The 90.40% confidence across 3 files indicates this is an established architectural pattern rather than isolated defensive coding

## Consequences

Positive:
- Test suite continues execution even when individual tests reference missing code blocks or directives
- Clear error reporting paths enable detailed diagnostics about what data was expected but not found
- Eliminates entire class of panic-based runtime failures in test infrastructure
- Enables incremental test authoring where not all referenced elements need to exist initially

Negative:
- Requires explicit None-case handling at every external data access point, increasing code verbosity
- May mask configuration errors if None cases are handled with silent fallbacks rather than warnings
- Performance overhead of Option wrapping and pattern matching compared to direct indexing (minimal in practice)
- Developers must remember to use .get() rather than index operators, requiring code review vigilance

## Alternatives

- Use direct indexing with panics and rely on comprehensive test coverage to catch missing data (rejected)
  Rejected because: Panics abort entire test suite execution, preventing collection of results from remaining tests and providing poor user experience
  When valid: Never appropriate for test infrastructure that should maximize result collection
- Pre-validate all external data references during parsing phase and guarantee completeness before execution (rejected)
  Rejected because: Overly restrictive for incremental test development and prevents useful partial test execution during authoring
  When valid: Could be offered as optional strict validation mode for CI environments
- Use Result types instead of Option to carry error context about why data is missing (deferred)
  Rejected because: Not rejected; could enhance error reporting but requires broader refactoring of return types
  When valid: Future enhancement if error context proves insufficient with current Option-based approach

## Risks

- Silent failures if None cases are handled with default values rather than explicit error reporting
  Mitigation: Establish code review guidelines requiring explicit logging or error messages when external data access returns None
  Owner: mdtest maintainers
- Inconsistent application of pattern if new contributors use direct indexing in new code paths
  Mitigation: Add clippy lint configuration to warn on indexing operations for known external data types
  Owner: engineering team
- Performance degradation if .get() pattern is over-applied to internal data structures where panics are acceptable
  Mitigation: Document clear scope boundaries distinguishing external vs internal data access patterns
  Owner: engineering team

## Implementation Notes

- Identify external data structures by their role as boundaries: collections populated from parsed markdown, user configuration, or test file references
- Use descriptive variable names for Option results (e.g., maybe_block, directive_opt) to signal None-handling requirement
- Prefer match expressions over if-let when None case requires error reporting to make both paths explicit
- Consider wrapping common access patterns (e.g., get_code_block_at_index) in helper methods that standardize error messages

## Continuation Context


Verify commands:
- grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)' | wc -l
- ! grep -r 'unwrap()\|expect(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)'
- cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep -c 'crates/mdtest/src/'

Accept when:
- All external data collection access (code_blocks, directives, files) uses .get() method returning Option
- No unwrap() or expect() calls exist on external data collection access results
- Clippy indexing_slicing warnings are zero for mdtest crate source files

## Enforcement

- Verified by: Code review checklist requiring verification of .get() usage for external data access
- Verified by: Clippy lint configuration with clippy::indexing_slicing enabled as warning
- Verified by: Automated grep-based verification in CI checking for prohibited patterns
- Violation handling: CI build warnings for direct indexing on external collections
- Violation handling: Code review rejection for new code using unwrap/expect on external data access
- Violation handling: Post-merge review if violations slip through, with follow-up refactoring task created
- Exception process: Document exception rationale in code comment explaining why data existence is guaranteed
- Exception process: Obtain approval from mdtest crate maintainer during code review
- Exception process: Add test coverage demonstrating the guarantee holds under all execution paths