# Standardize Rust Type System for Data Modeling in Public API Modules: Public Data Structures

These rules are ALWAYS ACTIVE for all public data structures (structs, enums, type aliases) in the mdtest crate that are exposed through public API surfaces, including lib.rs, diagnostic.rs, parser.rs, and matcher.rs.

### Rules

- **R-PUBDATA-001** MUST: Public data structures MUST derive standard traits (Clone, Debug, Default, Deserialize) appropriate to their usage context to ensure interoperability with serialization and debugging infrastructure.

### Verify

```bash
# Check that all public structs and enums have explicit derive attributes
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | xargs -I {} sh -c 'echo {}; grep -A 5 "{}" | grep "#\[derive"'

# Verify explicit std imports are present in key modules
rg 'use std::(fmt|ops|borrow|cmp|sync)' crates/mdtest/src/ --count

# Run clippy with strict import checking
cargo clippy --all-targets -- -W unused-imports -D warnings

# Verify all tests pass without type conversion errors
cargo test --package mdtest -- --test-threads=1
```

**Accept when:**
- All public structs and enums in crates/mdtest/src/*.rs have explicit derive attributes for at least Debug
- Grep for 'use std::' returns matches in lib.rs, diagnostic.rs, parser.rs, and matcher.rs
- Cargo clippy reports no unused import warnings in the mdtest crate
- All tests in the mdtest package pass without type conversion errors

<enforcement>
Claude Code MUST NOT skip or defer verification. All public data structures must be audited for compliance with derive requirements and explicit import patterns before code review approval.
</enforcement>