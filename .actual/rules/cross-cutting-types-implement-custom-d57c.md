# Standardize Rust Type System for Data Modeling with Derive Macros and Standard Library Types: Types Implement Custom

These rules are ALWAYS ACTIVE for all data model type definitions in the mdtest crate and related modules that interact with the ruff ecosystem libraries.

### Rules

- **R-TYPES-001** MAY: Types MAY implement custom Display, LowerHex, or Write traits from std::fmt when specialized formatting is required.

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
- Custom fmt trait implementations are documented with justification in type-level comments

<enforcement>
Clause Code MUST NOT skip or defer verification. All new struct definitions MUST include derive(Debug) at minimum. Custom trait implementations require documented justification and code review approval.
</enforcement>