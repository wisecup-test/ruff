# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: Collection Access Operations

These rules are ALWAYS ACTIVE for all public API surfaces in the mdtest crate that process external input from markdown test files, code blocks, file paths, and diagnostic data.

### Rules

- **R-VALIDATION-001** SHOULD: Collection access operations (get, iter) SHOULD use Option-returning methods rather than panicking indexing to handle missing data gracefully.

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
Clause Code MUST NOT skip or defer verification. All public API surfaces must be reviewed for compliance with collection access patterns before merge.
</enforcement>