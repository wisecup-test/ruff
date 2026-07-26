# Standardize Rust Type System for Data Modeling in Public API Modules: Public Functions Accept

These rules are ALWAYS ACTIVE for all public structs, enums, type aliases, and function signatures in the mdtest crate that cross module boundaries or expose parsing, matching, diagnostic, and test execution capabilities.

### Rules

- **R-RUST-TYPE-001** SHOULD: Public API functions SHOULD accept generic parameters constrained by traits (Display, Write, Hash) rather than concrete types to maximize reusability.

### Verify

```bash
# Verify public structs and enums have explicit derive attributes
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | xargs -I {} sh -c 'echo {}; grep -A 5 "{}" | grep "#\[derive"'

# Count std type imports in public API modules
rg 'use std::(fmt|ops|borrow|cmp|sync)' crates/mdtest/src/ --count

# Run clippy with unused imports check
cargo clippy --all-targets -- -W unused-imports -D warnings

# Run all mdtest tests
cargo test --package mdtest -- --test-threads=1
```

**Accept when:**
- All public structs and enums in crates/mdtest/src/*.rs have explicit derive attributes for at least Debug
- Grep for 'use std::' returns matches in lib.rs, diagnostic.rs, parser.rs, and matcher.rs
- Cargo clippy reports no unused import warnings in the mdtest crate
- All tests in the mdtest package pass without type conversion errors

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API functions and types must be reviewed for compliance with trait-based generic parameter constraints and explicit derive attributes before code is accepted.
</enforcement>