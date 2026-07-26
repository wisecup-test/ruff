# Standardize Public API Contracts with Explicit Visibility and Naming Conventions: Public Error Handling

These rules are ALWAYS ACTIVE for all public functions and types exposed through the mdtest crate's public API surface, including lib.rs, parser.rs, and matcher.rs modules.

### Rules

- **R-PUB-001** SHOULD: Public error handling APIs (write_error, write_inconsistency) SHOULD use standard formatting traits (Display, Write) for consistent output.
- **R-PUB-002** MUST: All public functions in mdtest crate MUST use explicit 'pub' visibility and follow verb/noun naming conventions.
- **R-PUB-003** MUST: Public API documentation MUST be complete with rustdoc comments including examples, panics, and errors sections for core functions (run, parse, match_file).
- **R-PUB-004** MUST: Internal implementation types MUST NOT leak through public function signatures without wrapper types or newtype patterns.
- **R-PUB-005** SHOULD: Internal-only public APIs (pub for testing) SHOULD use #[doc(hidden)] attribute to hide from public documentation.

### Verify

```bash
# Verify explicit pub visibility and naming conventions
grep -r 'pub fn' crates/mdtest/src/*.rs | grep -E '(run|parse|match_file|write_error|files|configuration|iter|push|new)'

# Verify documentation generation
cargo doc --no-deps --package mdtest && test -d target/doc/mdtest

# Track public API surface changes
cargo public-api --simplified crates/mdtest 2>/dev/null || echo 'Install cargo-public-api for API tracking'
```

**Accept when:**
- All public functions in mdtest crate use explicit 'pub' visibility and follow verb/noun naming conventions
- Public API documentation is complete with examples for core functions (run, parse, match_file)
- No internal implementation types leak through public function signatures without wrapper types
- Public error handling APIs use standard formatting traits (Display, Write)
- Internal-only public APIs are marked with #[doc(hidden)]

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement.
</enforcement>