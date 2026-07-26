# Adopt std Input Validation Pattern in Testing Infrastructure: Comparison Operations Validated

These rules are ALWAYS ACTIVE for all markdown parsing code in crates/mdtest/src/parser.rs, diagnostic processing code in crates/mdtest/src/diagnostic.rs, pattern matching code in crates/mdtest/src/matcher.rs, test execution code in crates/mdtest/src/lib.rs, environment variable reads for test configuration, and file path operations on test files and snapshots.

### Rules

- **R-VALIDATION-001** SHOULD: Comparison operations on validated inputs SHOULD use std::cmp::Ordering for explicit ordering semantics.

### Verify

```bash
# Verify all environment variable reads are wrapped in Result handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'Result' | wc -l | grep '^0$'

# Verify all slice/collection indexing uses checked methods
grep -r '\.get(' crates/mdtest/src/ | grep -v 'unwrap_or\|ok_or\|?' | wc -l

# Run clippy with strict indexing and unwrap lints
cargo clippy --all-targets -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All environment variable reads are wrapped in Result handling with validation
- All slice/collection indexing uses checked methods (.get()) or validated Range types
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- Comparison operations use std::cmp::Ordering for explicit ordering semantics on validated inputs

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for the mdtest testing infrastructure codebase.
</enforcement>