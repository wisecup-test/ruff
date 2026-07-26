# Standardize Public API Contracts with Explicit Visibility and Naming Conventions: Public Functions Use

These rules are ALWAYS ACTIVE for all public functions and types exposed through the mdtest crate's public API surface, including lib.rs, parser.rs, and matcher.rs modules.

### Rules

- **R-PUB-001** MUST: All public API functions MUST use explicit 'pub' visibility modifiers to declare external contract boundaries.
- **R-PUB-002** MUST: Public functions MUST follow verb/noun naming conventions (e.g., run, parse, match_file, write_error, files, configuration, iter, push, new).
- **R-PUB-003** MUST: All public items MUST have rustdoc documentation including examples, panics, and errors sections where applicable.
- **R-PUB-004** SHOULD: Public function signatures SHOULD avoid exposing internal implementation types; use newtype patterns and wrapper types to isolate internal representations.
- **R-PUB-005** SHOULD: Internal-only public APIs (pub for testing) SHOULD use #[doc(hidden)] attribute to hide from public documentation.
- **R-PUB-006** MAY: Breaking changes in pre-1.0 versions MAY be made with documented migration paths in CHANGELOG.

### Verify

```bash
# Verify all public functions use explicit 'pub' visibility
grep -r 'pub fn' crates/mdtest/src/*.rs | grep -E '(run|parse|match_file|write_error|files|configuration|iter|push|new)'

# Verify documentation builds successfully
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
- Rustdoc builds without warnings and all public items are documented
- cargo-public-api detects no unintended API surface changes

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review MUST block merges that introduce public functions without documentation. CI pipeline MUST fail if public API changes are detected without corresponding version bump. Deprecation warnings MUST be issued for 2 minor versions before removing public APIs.
</enforcement>