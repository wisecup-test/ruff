# Standardize Public API Contracts with Explicit Visibility and Naming Conventions: Public Contracts Use

These rules are ALWAYS ACTIVE for all public API functions and types exposed through the mdtest crate's core modules (lib.rs, parser.rs, matcher.rs).

### Rules

- **R-PUB-001** MUST: Public API contracts MUST use stable external types from dependencies (std, ruff_db, camino, serde) rather than internal implementation types.
- **R-PUB-002** MUST: All public functions in mdtest crate MUST use explicit 'pub' visibility and follow verb/noun naming conventions.
- **R-PUB-003** MUST: Public API documentation MUST be complete with rustdoc comments including examples, panics, and errors sections for core functions (run, parse, match_file, write_error, write_inconsistency, files, configuration, iter, push, new).
- **R-PUB-004** MUST: Internal implementation types exposed through public function signatures MUST be wrapped using newtype patterns or wrapper types to isolate internal representations from public contracts.
- **R-PUB-005** MUST: Internal-only public APIs (pub for testing) MUST use #[doc(hidden)] attribute.
- **R-PUB-006** SHOULD: Public API surface changes SHOULD be tracked using cargo-public-api or similar tools across releases.
- **R-PUB-007** SHOULD: Semantic versioning and deprecation warnings SHOULD be implemented before removing or changing public APIs.

### Verify

```bash
# Verify explicit pub visibility and naming conventions
grep -r 'pub fn' crates/mdtest/src/*.rs | grep -E '(run|parse|match_file|write_error|write_inconsistency|files|configuration|iter|push|new)'

# Verify documentation generation
cargo doc --no-deps --package mdtest && test -d target/doc/mdtest

# Track public API surface
cargo public-api --simplified crates/mdtest 2>/dev/null || echo 'Install cargo-public-api for API tracking'

# Verify rustdoc coverage
cargo test --doc --package mdtest
```

**Accept when:**
- All public functions in mdtest crate use explicit 'pub' visibility and follow verb/noun naming conventions
- Public API documentation is complete with examples for core functions (run, parse, match_file, write_error, write_inconsistency, files, configuration, iter, push, new)
- No internal implementation types leak through public function signatures without wrapper types
- Internal-only public APIs are marked with #[doc(hidden)]
- cargo doc builds successfully without warnings
- cargo public-api detects no unintended API surface changes

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline MUST run cargo-public-api to detect unintended API surface changes. Code review MUST block merges that introduce public functions without documentation. Violations result in build failure if public API changes are detected without corresponding version bump.
</enforcement>