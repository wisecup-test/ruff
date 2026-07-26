# Adopt Rust Standard Library Types for Domain Model Imports: Domain Models Use

These rules are ALWAYS ACTIVE for all domain model files in crates/mdtest/src/ and new domain modeling code in Rust projects using the ruff_db ecosystem.

### Rules

- **R-STD-001** SHOULD: Domain models SHOULD use std::borrow::Cow for copy-on-write semantics when representing potentially borrowed data.
- **R-STD-002** SHOULD: Domain model files SHOULD include a standard import block: `use std::{borrow::Cow, cmp::Ordering, fmt::{Display, Formatter, Write}, ops::{Deref, Range}}`.
- **R-STD-003** SHOULD: Domain structs SHOULD derive Clone and Debug by default; add Default, PartialEq, Eq, PartialOrd, Ord as semantically appropriate.
- **R-STD-004** SHOULD: Domain types with canonical string representations SHOULD implement the Display trait; use Debug for diagnostic output only.
- **R-STD-005** SHOULD: Text ranges and offsets SHOULD use std::ops::Range<usize> or ruff_text_size::TextRange for consistency with the ruff ecosystem.
- **R-STD-006** MAY: Custom domain-specific types MAY be introduced only when std types are demonstrably insufficient, with architecture review approval and documented exceptions.

### Verify

```bash
# Count std library imports in domain model files
grep -r "use std::" crates/mdtest/src/*.rs | grep -E "(ops|fmt|borrow|cmp)" | wc -l

# Ripgrep verification for standard library imports
rg "^use std::(ops|fmt|borrow|cmp)" crates/mdtest/src/ --count

# Clippy checks for missing trait implementations
cargo clippy -- -W clippy::use_self -W clippy::missing_trait_methods
```

**Accept when:**
- All domain model files in crates/mdtest/src/ contain at least one import from std::{ops, fmt, borrow, or cmp}.
- Grep verification commands return non-zero counts indicating presence of standard library imports.
- Clippy passes without warnings about missing standard trait implementations on public domain types.
- New domain model files follow the standard import block pattern.
- Custom types introduced have documented exceptions with architecture review approval.

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model files MUST be checked for std library type usage before merge. Custom types require explicit exception documentation.
</enforcement>