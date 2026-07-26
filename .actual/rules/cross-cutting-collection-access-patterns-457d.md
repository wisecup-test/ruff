# Standardize Rust Type System for Data Modeling with Derive Macros and Standard Library Types: Collection Access Patterns

These rules are ALWAYS ACTIVE for all data model structs and collection access patterns in the mdtest crate and related modules that interact with the ruff ecosystem.

### Rules

- **R-RUST-TYPES-001** SHOULD: Collection access patterns SHOULD use standard iterator methods (.iter(), .get()) rather than custom accessor implementations.

### Verify

```bash
# Verify derive macro usage across data models
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Verify standard library Range usage
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify Cow usage for string handling
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage
grep -r 'ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All data model structs in mdtest crate use derive macros for at least Clone and Debug traits
- Text position and range types consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed rather than raw numeric types
- Collection access patterns use standard library iterator methods (.iter(), .get()) without custom accessor trait implementations

<enforcement>
Clause Code MUST NOT skip or defer verification. Code review checklist requires derive macro usage for new struct definitions. Clippy lints configured to warn on manual trait implementations where derive macros are applicable. Integration tests verify type compatibility with ruff ecosystem libraries at module boundaries. CI pipeline fails if new struct definitions lack derive(Debug) at minimum.
</enforcement>