# Standardize Rust Type System for Data Modeling with Derive Macros and Standard Library Types: Struct Definitions Use

These rules are ALWAYS ACTIVE for all struct definitions in the mdtest crate and related modules that implement data models for test files, code blocks, diagnostics, and parser state.

### Rules

- **R-STRUCT-001** MUST: Struct definitions MUST use derive macros to implement standard traits where applicable, including Clone, Debug, Default, and serde::Deserialize for serializable types.

### Verify

```bash
# Verify derive macro usage for Clone and Debug
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Verify standard library Range usage
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify Cow usage for efficient string handling
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage for position types
grep -r 'ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All data model structs in mdtest crate use derive macros for at least Clone and Debug traits
- Text position and range types consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed rather than raw numeric types
- Collection access patterns use standard library iterator methods (.iter(), .get()) without custom accessor trait implementations
- New struct definitions include derive(Debug) at minimum

<enforcement>
Clause Code MUST NOT skip or defer verification. Code review checklist MUST require derive macro usage for new struct definitions. CI pipeline MUST fail if new struct definitions lack derive(Debug) at minimum. Architecture review is REQUIRED for any proposal to introduce custom wrapper types around standard library primitives.
</enforcement>