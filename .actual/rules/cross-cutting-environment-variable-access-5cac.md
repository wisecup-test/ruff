# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: Environment Variable Access

These rules are ALWAYS ACTIVE for all public API surfaces in the mdtest crate that process external input from markdown test files, code blocks, file paths, and environment variables.

### Rules

- **R-ENV-001** MUST: Environment variable access (std::env::var) MUST handle Result types explicitly and validate content before use.
- **R-ENV-002** MUST: All public API functions accepting external input MUST use validated types (camino::Utf8Path, ruff_text_size::TextRange, ruff_source_file::OneIndexed, std::borrow::Cow) rather than raw String or &str.
- **R-ENV-003** MUST: Collection access in public APIs MUST use Option-returning methods (.get, .iter) rather than panicking operations (direct indexing).
- **R-ENV-004** SHOULD: Prefer std::borrow::Cow<str> over String for input parameters to allow zero-copy validation when input is already owned.
- **R-ENV-005** SHOULD: Wrap all file path parameters in camino::Utf8Path at public API boundaries to ensure UTF-8 validity and enable safe path manipulation.
- **R-ENV-006** SHOULD: Use ruff_text_size::TextRange and ruff_source_file::OneIndexed for all text offset operations to prevent out-of-bounds access and off-by-one errors.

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
- All public API functions accepting external input use validated types (Utf8Path, TextRange, OneIndexed, Cow) rather than raw String or &str
- Environment variable access uses explicit Result handling with validation before use
- Collection access in public APIs uses Option-returning methods (.get, .iter) rather than panicking operations
- Clippy lints for indexing_slicing and unwrap_used produce no warnings in mdtest crate

<enforcement>
Claude Code MUST NOT skip or defer verification. All environment variable access and public API input validation MUST comply with R-ENV-001 through R-ENV-006. Violations detected by clippy lints or grep patterns MUST be remediated before code review approval.
</enforcement>