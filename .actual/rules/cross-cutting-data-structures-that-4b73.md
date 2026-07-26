# Standardize Rust Type System for Data Modeling in Public API Modules: Data Structures That

These rules are ALWAYS ACTIVE for all public structs, enums, and type aliases in the mdtest crate, data structures used in function signatures with pub visibility, types that cross module boundaries within crates/mdtest, and diagnostic, parser, and matcher data models.

### Rules

- **R-RUST-TYPE-001** SHOULD: Data structures that may contain owned or borrowed data SHOULD use std::borrow::Cow to optimize memory allocation patterns.

### Verify

```bash
# Verify public structs and enums have derive attributes
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | xargs -I {} sh -c 'echo {}; grep -A 5 "{}" | grep "#\[derive"'

# Count std type imports in key modules
rg 'use std::(fmt|ops|borrow|cmp|sync)' crates/mdtest/src/ --count

# Run clippy with unused imports check
cargo clippy --all-targets -- -W unused-imports -D warnings

# Run mdtest package tests
cargo test --package mdtest -- --test-threads=1
```

**Accept when:**
- All public structs and enums in crates/mdtest/src/*.rs have explicit derive attributes for at least Debug
- Grep for 'use std::' returns matches in lib.rs, diagnostic.rs, parser.rs, and matcher.rs
- Cargo clippy reports no unused import warnings in the mdtest crate
- All tests in the mdtest package pass without type conversion errors

<enforcement>
Claude Code MUST NOT skip or defer verification. All public data structures must comply with explicit derive attributes and Cow usage patterns before code is considered complete.
</enforcement>
