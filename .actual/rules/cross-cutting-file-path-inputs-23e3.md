# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: File Path Inputs

These rules are ALWAYS ACTIVE for all public API surfaces in the mdtest crate that process external input from markdown test files, code blocks, file paths, and diagnostic data.

### Rules

- **R-FPATH-001** MUST: File path inputs MUST be validated using `camino::Utf8Path` to ensure UTF-8 validity and prevent path traversal attacks.
- **R-FPATH-002** MUST: All public API functions accepting external input MUST use validated types (`Utf8Path`, `TextRange`, `OneIndexed`, `Cow`) rather than raw `String` or `&str`.
- **R-FPATH-003** MUST: Environment variable access MUST use explicit `Result` handling with validation before use.
- **R-FPATH-004** MUST: Collection access in public APIs MUST use Option-returning methods (`.get()`, `.iter()`) rather than panicking operations (direct indexing).
- **R-FPATH-005** SHOULD: Prefer `std::borrow::Cow<str>` over `String` for input parameters to allow zero-copy validation when input is already owned.
- **R-FPATH-006** SHOULD: Use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` for all text offset operations to prevent out-of-bounds access and off-by-one errors.

### Verify

```bash
# Check for unvalidated string parameters in public APIs
grep -r 'pub fn.*(&str\|String)' crates/mdtest/src/*.rs | grep -v 'Utf8Path\|TextRange\|Cow' || echo 'No unvalidated string parameters in public APIs'

# Check environment variable handling
grep -r 'env::var' crates/mdtest/src/*.rs | grep -v 'match\|unwrap_or\|ok()' || echo 'All env::var calls handle Result explicitly'

# Check for unsafe indexing and unwrapping
cargo clippy -- -W clippy::indexing_slicing -W clippy::unwrap_used 2>&1 | grep -c 'crates/mdtest/src' || echo 'No unsafe indexing or unwrapping in mdtest'
```

**Accept when:**
- All public API functions accepting external input use validated types (`Utf8Path`, `TextRange`, `OneIndexed`, `Cow`) rather than raw `String` or `&str`
- Environment variable access uses explicit `Result` handling with validation before use
- Collection access in public APIs uses Option-returning methods (`.get()`, `.iter()`) rather than panicking operations
- Clippy lints for `indexing_slicing` and `unwrap_used` produce no warnings in mdtest crate
- File path parameters are wrapped in `camino::Utf8Path` at public API boundaries

<enforcement>
Clause Code MUST NOT skip or defer verification. All public API surfaces must be audited for compliance with R-FPATH-001 through R-FPATH-006 before changes are merged. Violations trigger CI pipeline failure and security team notification.
</enforcement>