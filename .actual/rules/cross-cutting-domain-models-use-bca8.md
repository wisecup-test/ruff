# Adopt Rust Standard Library Types for Domain Model Imports: Domain Models Use

These rules are ALWAYS ACTIVE for all domain model files in crates/mdtest/src/ and new domain modeling code in Rust projects using the ruff_db ecosystem.

### Rules

- **R-STDLIB-001** MAY: Domain models MAY use std::sync::LazyLock for lazy initialization of static domain data.
- **R-STDLIB-002** SHOULD: Domain models SHOULD import std::{borrow::Cow, cmp::Ordering, fmt::{Display, Formatter, Write}, ops::{Deref, Range}} as a standard import block.
- **R-STDLIB-003** SHOULD: Domain structs SHOULD derive(Clone, Debug) by default; add Default, PartialEq, Eq, PartialOrd, Ord as semantically appropriate.
- **R-STDLIB-004** SHOULD: Prefer std::borrow::Cow<'_, str> over String for domain fields that are frequently borrowed but occasionally owned.
- **R-STDLIB-005** SHOULD: Implement Display trait for domain types that have canonical string representations; use Debug for diagnostic output only.
- **R-STDLIB-006** SHOULD: When representing text ranges or offsets, use std::ops::Range<usize> or ruff_text_size::TextRange for consistency with the ruff ecosystem.

### Verify

```bash
# Verify standard library imports are present in domain model files
grep -r "use std::" crates/mdtest/src/*.rs | grep -E "(ops|fmt|borrow|cmp)" | wc -l

# Alternative ripgrep verification
rg "^use std::(ops|fmt|borrow|cmp)" crates/mdtest/src/ --count

# Check for missing trait implementations
cargo clippy -- -W clippy::use_self -W clippy::missing_trait_methods
```

**Accept when:**
- All domain model files in crates/mdtest/src/ contain at least one import from std::{ops, fmt, borrow, or cmp}
- Grep verification commands return non-zero counts indicating presence of standard library imports
- Clippy passes without warnings about missing standard trait implementations on public domain types
- New domain model files include the standard import block and appropriate derive macros

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model files MUST be checked for standard library type usage before merge. Code review MUST block merge if custom types are introduced without architecture review approval and documented exceptions.
</enforcement>