# Standardize Rust Type System for Data Modeling with Derive Macros and Standard Library Types: Data Models Use

These rules are ALWAYS ACTIVE for all data model struct definitions in the mdtest crate and related modules that interact with the ruff ecosystem libraries.

### Rules

- **R-DTYPES-001** SHOULD: Data models SHOULD use std::borrow::Cow for string fields that may be borrowed or owned to optimize memory allocation.
- **R-DTYPES-002** MUST: All data model structs MUST use derive macros for at least Clone and Debug traits.
- **R-DTYPES-003** SHOULD: Text position and range types SHOULD consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed rather than raw numeric types.
- **R-DTYPES-004** SHOULD: Collection access patterns SHOULD use standard library iterator methods (.iter(), .get()) without custom accessor trait implementations.

### Verify

```bash
# Verify derive macro usage for Clone and Debug
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Verify Range type usage from std::ops
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify Cow usage for string handling
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify TextRange usage from ruff_text_size
grep -r 'ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All data model structs in mdtest crate use derive macros for at least Clone and Debug traits
- Text position and range types consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed rather than raw numeric types
- Collection access patterns use standard library iterator methods (.iter(), .get()) without custom accessor trait implementations
- New struct definitions include derive(Debug) at minimum

<enforcement>
Clause Code MUST NOT skip or defer verification. Code review checklist MUST require derive macro usage for new struct definitions. CI pipeline MUST fail if new struct definitions lack derive(Debug). Architecture review is REQUIRED for any proposal to introduce custom wrapper types around standard library primitives.
</enforcement>