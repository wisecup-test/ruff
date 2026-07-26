# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: Text Range Offset

These rules are ALWAYS ACTIVE for all public API surfaces in lib.rs, diagnostic.rs, parser.rs, and matcher.rs that process external input from markdown test files, code blocks, file paths, and diagnostic data.

### Rules

- **R-TEXTRANGE-001** MUST: Text range and offset operations MUST use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` types to prevent out-of-bounds access.
- **R-TEXTRANGE-002** MUST: All file path parameters in public API functions MUST be wrapped in `camino::Utf8Path` at API boundaries to ensure UTF-8 validity and enable safe path manipulation.
- **R-TEXTRANGE-003** MUST: Environment variable access MUST use explicit `Result` matching and validate content before use; do not use `unwrap()` or `expect()` without validation.
- **R-TEXTRANGE-004** MUST: Collection access in public APIs MUST use Option-returning methods (`.get()`, `.iter()`) rather than indexing operations to avoid panics.
- **R-TEXTRANGE-005** SHOULD: Prefer `std::borrow::Cow<str>` over `String` for input parameters to allow zero-copy validation when input is already owned.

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
- All public API functions accepting external input use validated types (`Utf8Path`, `TextRange`, `OneIndexed`, `Cow`) rather than raw `String` or `&str`
- Environment variable access uses explicit `Result` handling with validation before use
- Collection access in public APIs uses Option-returning methods (`.get()`, `.iter()`) rather than panicking operations
- Clippy lints for `indexing_slicing` and `unwrap_used` produce no warnings in mdtest crate

<enforcement>
Clause Code MUST NOT skip or defer verification. All public API surfaces must be audited for compliance with R-TEXTRANGE-001 through R-TEXTRANGE-005 before merge. Security review is mandatory for any exceptions to these rules.
</enforcement>