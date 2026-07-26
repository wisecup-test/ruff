# Standardize Public API Surface with Explicit Visibility Markers: Helper Functions Error

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate (lib.rs, parser.rs, matcher.rs) and any public functions forming the testing framework API surface.

### Rules

- **R-API-001** MUST: Mark all intended public API functions (run, parse, match_file, files, configuration, should_expect_panic) with explicit 'pub' visibility.
- **R-API-002** SHOULD: Helper functions for error handling (write_error, write_inconsistency) SHOULD use restricted visibility unless part of the public contract.
- **R-API-003** SHOULD: Use 'pub(crate)' for functions that need cross-module access within the crate but should not be exposed externally.
- **R-API-004** MUST: Default to private visibility for all new functions; add 'pub' only when external access is explicitly required.
- **R-API-005** SHOULD: Document the intended purpose and stability guarantees of all public functions in their doc comments.

### Verify

```bash
# Verify intended public API functions are marked 'pub'
grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|parse|match_file|files|configuration|should_expect_panic)'

# Generate documentation to verify public API surface
cargo doc --no-deps --package mdtest && ls target/doc/mdtest/

# Verify internal helper functions are not marked 'pub'
rg 'pub\s+fn\s+(write_error|write_inconsistency|to_code_block_backtick_offsets)' crates/mdtest/src/ || echo 'Internal functions properly restricted'
```

**Accept when:**
- All intended public API functions (run, parse, match_file, files, configuration, should_expect_panic) are marked 'pub' and appear in generated documentation
- Internal helper functions (write_error, write_inconsistency, to_code_block_backtick_offsets) are not marked 'pub' or use 'pub(crate)' for internal access
- Cargo doc generates documentation only for the intended public API surface without exposing internal implementation details
- Code review verifies visibility markers align with API design intent

<enforcement>
Claude Code MUST NOT skip or defer verification. Rust compiler enforces visibility rules at compile time. CI pipeline MUST run 'cargo doc' to verify public API surface matches expectations. Code review feedback MUST request justification for new 'pub' markers on functions.
</enforcement>