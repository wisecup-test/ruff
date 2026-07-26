# Standardize Rust Type System for Data Modeling with Derive Macros and Standard Library Types: Data Models Use

These rules are ALWAYS ACTIVE for all data model struct definitions and type declarations in the mdtest crate and related modules that interact with the ruff ecosystem libraries.

### Rules

- **R-RUST-DM-001** MUST: Data models MUST use Rust's standard library types (std::ops::Range, std::borrow::Cow, std::ops::Deref) for core structural patterns rather than custom implementations.
- **R-RUST-DM-002** MUST: All new data model structs MUST use derive macros for at least Clone and Debug traits.
- **R-RUST-DM-003** SHOULD: Use derive(Default) for types with sensible defaults.
- **R-RUST-DM-004** SHOULD: Use derive(Deserialize) for types requiring configuration or serialization.
- **R-RUST-DM-005** MUST: Text position and range types MUST use ruff_text_size::TextRange and ruff_source_file::OneIndexed rather than raw numeric types when interacting with ruff ecosystem libraries.
- **R-RUST-DM-006** SHOULD: Use std::borrow::Cow<'a, str> for string fields in parser and matcher contexts where input may be borrowed from source text or owned after transformation.
- **R-RUST-DM-007** MUST: Collection access patterns MUST use standard library iterator methods (.iter(), .get()) without custom accessor trait implementations.
- **R-RUST-DM-008** MUST: Custom wrapper types around standard library primitives MUST NOT be introduced without documented technical justification and architecture review approval.

### Verify

```bash
# Verify derive macro usage for Clone and Debug
grep -r 'derive.*Clone.*Debug' crates/mdtest/src/ | wc -l

# Verify std::ops::Range usage
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify std::borrow::Cow usage
grep -r 'use std::borrow::Cow' crates/mdtest/src/ | wc -l

# Verify ruff_text_size::TextRange usage
grep -r 'ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All data model structs in mdtest crate use derive macros for at least Clone and Debug traits
- Text position and range types consistently use ruff_text_size::TextRange and ruff_source_file::OneIndexed rather than raw numeric types
- Collection access patterns use standard library iterator methods (.iter(), .get()) without custom accessor trait implementations
- No custom wrapper types around standard library primitives exist without documented justification

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checklist MUST require derive macro usage for new struct definitions. Clippy lints MUST be configured to warn on manual trait implementations where derive macros are applicable. CI pipeline MUST fail if new struct definitions lack derive(Debug) at minimum. Architecture review is REQUIRED for any proposal to introduce custom wrapper types around standard library primitives.
</enforcement>