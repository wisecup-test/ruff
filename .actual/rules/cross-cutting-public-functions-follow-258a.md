# Standardize Public API Contracts with Explicit Visibility and Naming Conventions: Public Functions Follow

These rules are ALWAYS ACTIVE for all public functions and types exposed through the mdtest crate's public API surface, including lib.rs, parser.rs, and matcher.rs modules.

### Rules

- **R-API-001** MUST: Public API functions MUST follow consistent naming conventions: verbs for actions (run, parse, match_file), nouns for accessors (files, configuration).
- **R-API-002** MUST: All public functions in mdtest crate MUST use explicit 'pub' visibility modifiers.
- **R-API-003** MUST: Public function signatures MUST NOT expose internal implementation types without wrapper types or newtype patterns.
- **R-API-004** MUST: All public items MUST have rustdoc documentation including examples, panics, and errors sections where applicable.
- **R-API-005** SHOULD: Internal-only public APIs (pub for testing) SHOULD use #[doc(hidden)] attribute.
- **R-API-006** SHOULD: Public API changes SHOULD be tracked and validated against semantic versioning constraints.

### Verify

```bash
# Check for public functions following naming conventions
grep -r 'pub fn' crates/mdtest/src/*.rs | grep -E '(run|parse|match_file|write_error|files|configuration|iter|push|new)'

# Verify documentation generation succeeds
cargo doc --no-deps --package mdtest && test -d target/doc/mdtest

# Track public API surface (if cargo-public-api is available)
cargo public-api --simplified crates/mdtest 2>/dev/null || echo 'Install cargo-public-api for API tracking'

# Check for rustdoc coverage on public items
cargo test --doc --package mdtest
```

**Accept when:**
- All public functions in mdtest crate use explicit 'pub' visibility and follow verb/noun naming conventions
- Public API documentation is complete with examples for core functions (run, parse, match_file)
- No internal implementation types leak through public function signatures without wrapper types
- cargo doc builds successfully without warnings
- All public items have rustdoc comments

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API changes MUST be reviewed against these rules before acceptance. CI pipeline MUST run cargo-public-api to detect unintended API surface changes. Code review MUST block merges that introduce public functions without documentation.
</enforcement>