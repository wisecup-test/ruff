# Standardize Rust Type System for Data Modeling in Public API Modules: Diagnostic Error Types

These rules are ALWAYS ACTIVE for all public structs, enums, and type aliases in the mdtest crate, data structures used in function signatures with pub visibility, types that cross module boundaries within crates/mdtest, and diagnostic, parser, and matcher data models.

### Rules

- **R-DIAG-001** MUST: Diagnostic and error types MUST implement std::fmt::Display and integrate with std::backtrace::BacktraceStatus for debugging support.
- **R-DIAG-002** MUST: All public structs and enums in crates/mdtest/src/*.rs MUST have explicit derive attributes for at least Debug.
- **R-DIAG-003** MUST: Use declarations MUST be explicit (not glob imports) and grouped by source: std types first, external crates second, internal crate modules third, maintaining alphabetical order within each group.
- **R-DIAG-004** SHOULD: When adding new public data structures, consult existing patterns in diagnostic.rs and parser.rs for consistent derive attribute selection.
- **R-DIAG-005** SHOULD: Document any manual trait implementations with comments explaining why derive was insufficient and what invariants the custom implementation maintains.

### Verify

```bash
# Verify all public structs and enums have derive attributes
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | xargs -I {} sh -c 'echo {}; grep -A 5 "{}" | grep "#\[derive"'

# Count std type imports
rg 'use std::(fmt|ops|borrow|cmp|sync)' crates/mdtest/src/ --count

# Run clippy with unused imports check
cargo clippy --all-targets -- -W unused-imports -D warnings

# Run tests
cargo test --package mdtest -- --test-threads=1

# Verify Display trait implementation on diagnostic types
grep -r 'impl.*Display' crates/mdtest/src/diagnostic.rs
```

**Accept when:**
- All public structs and enums in crates/mdtest/src/*.rs have explicit derive attributes for at least Debug
- Grep for 'use std::' returns matches in lib.rs, diagnostic.rs, parser.rs, and matcher.rs
- Cargo clippy reports no unused import warnings in the mdtest crate
- All tests in the mdtest package pass without type conversion errors
- Diagnostic and error types implement std::fmt::Display
- Use declarations are explicit and properly grouped by source

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement.
</enforcement>