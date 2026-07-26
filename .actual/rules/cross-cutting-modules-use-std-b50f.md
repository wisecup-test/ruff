# Standardize Rust Type System for Data Modeling in Public API Modules: Modules Use Std

These rules are ALWAYS ACTIVE for all public structs, enums, and type aliases in the mdtest crate, data structures used in function signatures with pub visibility, types that cross module boundaries within crates/mdtest, and diagnostic, parser, and matcher data models.

### Rules

- **R-MDTEST-001** MUST: All public structs and enums in crates/mdtest/src/*.rs have explicit derive attributes for at least Debug.
- **R-MDTEST-002** MUST: Use explicit use declarations from std (std::fmt, std::ops, std::borrow, std::cmp, std::sync) rather than glob imports or prelude reliance.
- **R-MDTEST-003** MUST: Group use declarations by source: std types first, external crates second, internal crate modules third, maintaining alphabetical order within each group.
- **R-MDTEST-004** SHOULD: Apply derive macros for trait implementations (Display, Debug, Clone, Deserialize) on public data structures to reduce boilerplate and ensure consistency.
- **R-MDTEST-005** MAY: Modules MAY use std::sync::LazyLock for compile-time initialization of static data structures that support runtime operations.
- **R-MDTEST-006** MUST: Document any manual trait implementations with comments explaining why derive was insufficient and what invariants the custom implementation maintains.
- **R-MDTEST-007** MUST: Enable Rust compiler warnings for unused imports (warn(unused_imports)) and integrate cargo clippy checks in CI to automatically detect stale declarations.

### Verify

```bash
# Verify all public structs and enums have explicit derive attributes
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | xargs -I {} sh -c 'echo {}; grep -A 5 "{}" | grep "#\[derive"'

# Verify explicit std imports are present
rg 'use std::(fmt|ops|borrow|cmp|sync)' crates/mdtest/src/ --count

# Run clippy with unused imports check
cargo clippy --all-targets -- -W unused-imports -D warnings

# Run all tests
cargo test --package mdtest -- --test-threads=1
```

**Accept when:**
- All public structs and enums in crates/mdtest/src/*.rs have explicit derive attributes for at least Debug
- Grep for 'use std::' returns matches in lib.rs, diagnostic.rs, parser.rs, and matcher.rs
- Cargo clippy reports no unused import warnings in the mdtest crate
- All tests in the mdtest package pass without type conversion errors

<enforcement>
Clause Code MUST NOT skip or defer verification. Violations are caught by CI pipeline clippy checks with -W unused-imports and -D warnings flags, code review checklists, and pre-commit hooks. Pull requests are blocked until compliance is confirmed.
</enforcement>