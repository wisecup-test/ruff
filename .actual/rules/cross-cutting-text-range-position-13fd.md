# Standardize Rust Type System for Data Modeling with Derive Macros and Standard Library Types: Text Range Position

These rules are ALWAYS ACTIVE for all data model structs and type definitions in the mdtest crate that handle test files, code blocks, diagnostics, and parser state.

### Rules

- **R-TEXT-RANGE-001** MUST: Text range and position types MUST use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` for compatibility with the ruff ecosystem.
- **R-TEXT-RANGE-002** MUST: All data model structs MUST use derive macros for at least `Clone` and `Debug` traits.
- **R-TEXT-RANGE-003** SHOULD: Use `std::borrow::Cow<'a, str>` for string fields in parser and matcher contexts where input may be borrowed from source text or owned after transformation.
- **R-TEXT-RANGE-004** SHOULD: Prefer `ruff_text_size::TextRange` over `std::ops::Range<usize>` for any position or span types that interact with ruff ecosystem libraries.
- **R-TEXT-RANGE-005** SHOULD: Access collections using standard iterator methods (`.iter()`, `.get()`) rather than implementing custom accessor traits.

### Verify

```bash
# Verify derive macro usage for Clone and Debug
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Verify use of std::ops::Range
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify use of std::borrow::Cow
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage
grep -r 'ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All data model structs in mdtest crate use derive macros for at least `Clone` and `Debug` traits
- Text position and range types consistently use `ruff_text_size::TextRange` and `ruff_source_file::OneIndexed` rather than raw numeric types
- Collection access patterns use standard library iterator methods (`.iter()`, `.get()`) without custom accessor trait implementations
- New struct definitions include `derive(Debug)` at minimum

<enforcement>
Clause Code MUST NOT skip or defer verification. Code review checklist MUST require derive macro usage for new struct definitions. CI pipeline MUST fail if new struct definitions lack `derive(Debug)`. Architecture review is REQUIRED for any proposal to introduce custom wrapper types around standard library primitives.
</enforcement>