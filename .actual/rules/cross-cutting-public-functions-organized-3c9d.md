# Standardize Public API Contracts with Explicit Visibility and Naming Conventions: Public Functions Organized

These rules are ALWAYS ACTIVE for all public functions and types exposed through the mdtest crate's public API surface, including lib.rs, parser.rs, and matcher.rs modules.

### Rules

- **R-API-001** SHOULD: Public API functions SHOULD be organized into logical modules (lib.rs for execution, parser.rs for parsing, matcher.rs for matching) with clear separation of concerns.
- **R-API-002** MUST: All public functions in mdtest crate MUST use explicit 'pub' visibility modifiers.
- **R-API-003** MUST: Public functions MUST follow verb/noun naming conventions (e.g., run, parse, match_file, write_error, files, configuration, iter, push, new).
- **R-API-004** MUST: Public API documentation MUST be complete with rustdoc comments including examples, panics, and errors sections for core functions.
- **R-API-005** MUST: Internal implementation types MUST NOT leak through public function signatures without wrapper types or newtype patterns.
- **R-API-006** SHOULD: Internal-only public APIs (pub for testing) SHOULD use #[doc(hidden)] attribute.
- **R-API-007** MUST: Public API changes MUST be tracked and documented; breaking changes require version bump and migration path in CHANGELOG.

### Verify

```bash
# Verify explicit pub visibility and naming conventions
grep -r 'pub fn' crates/mdtest/src/*.rs | grep -E '(run|parse|match_file|write_error|files|configuration|iter|push|new)'

# Verify documentation generation
cargo doc --no-deps --package mdtest && test -d target/doc/mdtest

# Track public API surface changes
cargo public-api --simplified crates/mdtest 2>/dev/null || echo 'Install cargo-public-api for API tracking'

# Verify rustdoc coverage
cargo test --doc --package mdtest
```

**Accept when:**
- All public functions in mdtest crate use explicit 'pub' visibility and follow verb/noun naming conventions
- Public API documentation is complete with examples for core functions (run, parse, match_file)
- No internal implementation types leak through public function signatures without wrapper types
- Rustdoc coverage checks pass with all public items documented
- cargo-public-api detects no unintended API surface changes without corresponding version bump

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement. Public API changes detected without documentation or version bump MUST cause CI build failure. Code review MUST block merges introducing public functions without documentation.
</enforcement>