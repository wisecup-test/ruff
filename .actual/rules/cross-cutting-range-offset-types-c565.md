# Standardize Rust Type System for Data Modeling in Public API Modules: Range Offset Types

These rules are ALWAYS ACTIVE for all public structs, enums, and type aliases in the mdtest crate, data structures used in function signatures with pub visibility, types that cross module boundaries within the crates/mdtest directory, and diagnostic, parser, and matcher data models.

### Rules

- **R-RANGE-001** MUST: Range and offset types MUST use specialized types from external libraries (ruff_text_size::TextRange, ruff_source_file::OneIndexed) when representing source code positions rather than primitive integers.

### Verify

```bash
# Inspect public structs and enums with derive attributes
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | xargs -I {} sh -c 'echo {}; grep -A 5 "{}" | grep "#\[derive"'

# Count std type imports in scope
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
- No primitive integer types (usize, u32) are used for source code positions in public API signatures

<enforcement>
Claude Code MUST NOT skip or defer verification. All public data structures representing ranges or offsets must use specialized types from ruff_text_size or ruff_source_file. Violations block pull requests until remediated.
</enforcement>