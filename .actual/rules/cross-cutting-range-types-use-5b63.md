# Adopt Rust Standard Library Types for Domain Model Imports: Range Types Use

These rules are ALWAYS ACTIVE for all domain model files in crates/mdtest/src/ that define domain models, diagnostics, parsers, or matchers, and for new domain modeling code in Rust projects using the ruff_db ecosystem.

### Rules

- **R-STDLIB-001** MUST: Range types MUST use `std::ops::Range` or `std::ops::Deref` for representing bounded intervals in domain models.
- **R-STDLIB-002** MUST: All domain model files MUST import from `std::{borrow, cmp, fmt, ops}` for core data modeling primitives.
- **R-STDLIB-003** SHOULD: Prefer `std::borrow::Cow<'_, str>` over `String` for domain fields that are frequently borrowed but occasionally owned.
- **R-STDLIB-004** SHOULD: Implement `Display` trait for domain types that have canonical string representations; use `Debug` for diagnostic output only.
- **R-STDLIB-005** SHOULD: Use `derive(Clone, Debug)` on domain structs by default; add `Default`, `PartialEq`, `Eq`, `PartialOrd`, `Ord` as semantically appropriate.
- **R-STDLIB-006** MAY: Use `ruff_text_size::TextRange` (which wraps std types) when representing text ranges or offsets for consistency with the ruff ecosystem.

### Verify

```bash
# Count standard library imports in domain model files
grep -r "use std::" crates/mdtest/src/*.rs | grep -E "(ops|fmt|borrow|cmp)" | wc -l

# Ripgrep verification for std imports
rg "^use std::(ops|fmt|borrow|cmp)" crates/mdtest/src/ --count

# Clippy checks for missing trait implementations
cargo clippy -- -W clippy::use_self -W clippy::missing_trait_methods
```

**Accept when:**
- All domain model files in `crates/mdtest/src/` contain at least one import from `std::{ops, fmt, borrow, or cmp}`
- Grep verification commands return non-zero counts indicating presence of standard library imports
- Clippy passes without warnings about missing standard trait implementations on public domain types
- New domain model files follow the standard import block pattern: `use std::{borrow::Cow, cmp::Ordering, fmt::{Display, Formatter, Write}, ops::{Deref, Range}}`

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review MUST block merge if custom types are introduced without architecture review approval. CI pipeline MUST fail if new domain model files lack std library imports for core primitives.
</enforcement>