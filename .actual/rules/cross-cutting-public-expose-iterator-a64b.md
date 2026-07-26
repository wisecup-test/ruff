# Standardize Public API Contracts with Explicit Visibility and Naming Conventions: Public Expose Iterator

These rules are ALWAYS ACTIVE for all public functions and types exposed through the mdtest crate's lib.rs, parser.rs, and matcher.rs modules.

### Rules

- **R-API-001** MUST: All public functions in mdtest crate modules use explicit `pub` visibility modifiers.
- **R-API-002** MUST: Public functions follow verb/noun naming conventions (e.g., run, parse, match_file, write_error, write_inconsistency, files, configuration, iter, push, new).
- **R-API-003** MAY: Public APIs MAY expose iterator patterns (iter, push, new) for collection-like operations when appropriate for the domain.
- **R-API-004** MUST: All public items include rustdoc documentation with examples, panics, and errors sections where applicable.
- **R-API-005** MUST: Internal implementation types MUST NOT leak through public function signatures without wrapper types or newtype patterns.
- **R-API-006** SHOULD: Internal-only public APIs (pub for testing) SHOULD use `#[doc(hidden)]` attribute.
- **R-API-007** MUST: Public API changes MUST be tracked and documented; breaking changes require version bump and migration path in CHANGELOG.

### Verify

```bash
# Verify explicit pub visibility on core functions
grep -r 'pub fn' crates/mdtest/src/*.rs | grep -E '(run|parse|match_file|write_error|write_inconsistency|files|configuration|iter|push|new)'

# Verify documentation generation succeeds
cargo doc --no-deps --package mdtest && test -d target/doc/mdtest

# Track public API surface (if cargo-public-api is available)
cargo public-api --simplified crates/mdtest 2>/dev/null || echo 'Install cargo-public-api for API tracking'

# Verify no internal types leak without wrappers
grep -r 'pub fn' crates/mdtest/src/*.rs | grep -v '-> ' | wc -l
```

**Accept when:**
- All public functions in mdtest crate use explicit `pub` visibility and follow verb/noun naming conventions
- Public API documentation is complete with examples for core functions (run, parse, match_file)
- No internal implementation types leak through public function signatures without wrapper types
- cargo doc builds successfully without warnings
- Public API surface changes are detected and documented before merge

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review MUST block merges that introduce public functions without documentation. CI pipeline MUST fail if public API changes are detected without corresponding version bump. Deprecation warnings MUST be issued for 2 minor versions before removing public APIs.
</enforcement>