# Standardize Rust Type System for Data Modeling in Public API Modules: Public Data Structures

These rules are ALWAYS ACTIVE for all public data structures, type aliases, and function signatures exposed through API boundaries in the mdtest crate.

### Rules

- **R-PUBDATA-001** MUST: All public data structures exposed through API boundaries MUST use explicit Rust use declarations for std types (std::fmt, std::ops, std::borrow, std::cmp, std::sync) rather than relying on prelude imports.
- **R-PUBDATA-002** MUST: All public structs and enums in scope MUST have explicit derive attributes for at least Debug.
- **R-PUBDATA-003** SHOULD: Group use declarations by source—std types first, external crates second, internal crate modules third—maintaining alphabetical order within each group.
- **R-PUBDATA-004** SHOULD: When adding new public data structures, consult existing patterns in diagnostic.rs and parser.rs for consistent derive attribute selection.
- **R-PUBDATA-005** MAY: Manually implement traits instead of using derive macros only when trait implementation requires custom logic that cannot be expressed through derive attributes (e.g., custom Display formatting with domain-specific rules).

### Verify

```bash
# Check for explicit std type imports in public API modules
grep -r 'use std::\(fmt\|ops\|borrow\|cmp\|sync\)' crates/mdtest/src/ --count

# Verify all public structs and enums have derive attributes
grep -r 'pub struct\|pub enum' crates/mdtest/src/*.rs | xargs -I {} sh -c 'echo {}; grep -B 1 "{}" | grep "#\[derive"'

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
Clause Code MUST NOT skip or defer verification. Violations block CI builds and pull requests until compliance is demonstrated.
</enforcement>