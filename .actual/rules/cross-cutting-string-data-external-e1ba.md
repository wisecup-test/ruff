# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: String Data External

These rules are ALWAYS ACTIVE for all public API surfaces in the mdtest crate that process external input from markdown test files, code blocks, file paths, and environment variables.

### Rules

- **R-VALIDATE-001** SHOULD: String data from external sources SHOULD use `std::borrow::Cow` to minimize allocations while maintaining ownership safety.
- **R-VALIDATE-002** MUST: All file path parameters in public API boundaries MUST be wrapped in `camino::Utf8Path` to ensure UTF-8 validity and enable safe path manipulation.
- **R-VALIDATE-003** MUST: All text offset operations exposed through public interfaces MUST use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` to prevent out-of-bounds access and off-by-one errors.
- **R-VALIDATE-004** MUST: Environment variable access MUST use explicit `Result` matching and validate content before use rather than using `unwrap()` or `expect()`.
- **R-VALIDATE-005** MUST: Collection access in public APIs MUST use Option-returning methods (`.get()`, `.iter()`) rather than indexing operations to avoid panics.
- **R-VALIDATE-006** MAY: Performance-critical internal paths MAY bypass validation types if input has been validated at the API boundary, provided this is documented with code comments and approved by security review.

### Verify

```bash
# Check for unvalidated string parameters in public APIs
grep -r 'pub fn.*(&str\|String)' crates/mdtest/src/*.rs | grep -v 'Utf8Path\|TextRange\|Cow' || echo 'No unvalidated string parameters in public APIs'

# Check that all env::var calls handle Result explicitly
grep -r 'env::var' crates/mdtest/src/*.rs | grep -v 'match\|unwrap_or\|ok()' || echo 'All env::var calls handle Result explicitly'

# Check for unsafe indexing or unwrapping in mdtest
cargo clippy -- -W clippy::indexing_slicing -W clippy::unwrap_used 2>&1 | grep -c 'crates/mdtest/src' || echo 'No unsafe indexing or unwrapping in mdtest'
```

**Accept when:**
- All public API functions accepting external input use validated types (`camino::Utf8Path`, `ruff_text_size::TextRange`, `ruff_source_file::OneIndexed`, `std::borrow::Cow`) rather than raw `String` or `&str`
- Environment variable access uses explicit `Result` handling with validation before use
- Collection access in public APIs uses Option-returning methods (`.get()`, `.iter()`) rather than panicking operations like direct indexing
- Clippy lints for `indexing_slicing` and `unwrap_used` produce no warnings in the mdtest crate
- All exceptions are documented with code comments explaining the validation point and security rationale

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All public API surfaces must be audited for compliance with R-VALIDATE-001 through R-VALIDATE-006 before code review approval.
</enforcement>