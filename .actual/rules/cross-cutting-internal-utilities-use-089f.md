# Standardize Public API Surface with Explicit Visibility Markers: Internal Utilities Use

These rules are ALWAYS ACTIVE for all Rust modules within the mdtest crate (lib.rs, parser.rs, matcher.rs) and any code defining public API surfaces or internal utilities requiring cross-module access.

### Rules

- **R-VIS-001** MAY: Internal utilities MAY use `pub(crate)` visibility for cross-module access within the same crate.
- **R-VIS-002** MUST: Default to private visibility for all new functions; add `pub` only when external access is explicitly required.
- **R-VIS-003** SHOULD: Use `pub(crate)` for functions that need cross-module access within the crate but should not be exposed externally.
- **R-VIS-004** SHOULD: Document the intended purpose and stability guarantees of all public functions in their doc comments.
- **R-VIS-005** SHOULD: Consider using Rust's `unreachable_pub` lint to detect public items that are never used outside the crate.

### Verify

```bash
# Verify intended public API functions are marked 'pub'
grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|parse|match_file|files|configuration|should_expect_panic)'

# Generate documentation to verify public API surface
cargo doc --no-deps --package mdtest && ls target/doc/mdtest/

# Verify internal functions are not marked 'pub' or use 'pub(crate)'
rg 'pub\s+fn\s+(write_error|write_inconsistency|to_code_block_backtick_offsets)' crates/mdtest/src/ || echo 'Internal functions properly restricted'
```

**Accept when:**
- All intended public API functions (run, parse, match_file, files, configuration, should_expect_panic) are marked `pub` and appear in generated documentation
- Internal helper functions (write_error, write_inconsistency, to_code_block_backtick_offsets) are not marked `pub` or use `pub(crate)` for internal access
- Cargo doc generates documentation only for the intended public API surface without exposing internal implementation details
- Code review verifies visibility markers align with API design intent

<enforcement>
Claude Code MUST NOT skip or defer verification. Rust compiler enforces visibility rules at compile time. CI pipeline MUST run `cargo doc` to verify public API surface matches expectations. Code review feedback MUST request justification for new `pub` markers on functions. Breaking changes to public API require major version bump per semantic versioning.
</enforcement>