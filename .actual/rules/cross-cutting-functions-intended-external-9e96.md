# Standardize Public API Surface with Explicit Visibility Markers: Functions Intended External

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate (lib.rs, parser.rs, matcher.rs) and any public functions forming the testing framework API surface.

### Rules

- **R-VIS-001** MUST: All functions intended for external consumption MUST be marked with explicit `pub` visibility.
- **R-VIS-002** MUST: Internal helper functions not part of the public contract MUST NOT be marked `pub` or MUST use `pub(crate)` for legitimate cross-module internal access only.
- **R-VIS-003** SHOULD: Default to private visibility for all new functions; add `pub` only when external access is explicitly required.
- **R-VIS-004** SHOULD: Use `pub(crate)` for functions that need cross-module access within the crate but should not be exposed externally.
- **R-VIS-005** SHOULD: Document the intended purpose and stability guarantees of all public functions in their doc comments.

### Verify

```bash
# Verify intended public API functions are marked pub
grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|parse|match_file|files|configuration|should_expect_panic)'

# Generate documentation to verify public API surface
cargo doc --no-deps --package mdtest && ls target/doc/mdtest/

# Verify internal functions are properly restricted
rg 'pub\s+fn\s+(write_error|write_inconsistency|to_code_block_backtick_offsets)' crates/mdtest/src/ || echo 'Internal functions properly restricted'
```

**Accept when:**
- All intended public API functions (run, parse, match_file, files, configuration, should_expect_panic) are marked `pub` and appear in generated documentation
- Internal helper functions (write_error, write_inconsistency, to_code_block_backtick_offsets) are not marked `pub` or use `pub(crate)` for internal access
- Cargo doc generates documentation only for the intended public API surface without exposing internal implementation details
- Data structures and types returned from or accepted by public functions have appropriate visibility markers
- Error types and diagnostic structures exposed to consumers are marked `pub`

<enforcement>
Claude Code MUST NOT skip or defer verification. All visibility markers must be reviewed during code review to ensure they align with the intended public contract. Rust compiler enforcement of visibility rules is mandatory.
</enforcement>