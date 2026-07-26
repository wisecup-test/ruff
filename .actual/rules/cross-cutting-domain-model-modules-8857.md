# Adopt Rust Standard Library Types for Domain Model Imports: Domain Model Modules

These rules are ALWAYS ACTIVE for all domain model modules in crates/mdtest/src/ that define domain models, diagnostics, parsers, or matchers, and for new domain modeling code in Rust projects using the ruff_db ecosystem.

### Rules

- **R-STDLIB-001** MUST: Domain model modules MUST import Rust standard library types (std::ops, std::fmt, std::borrow, std::cmp) for core data modeling primitives before introducing custom abstractions.
- **R-STDLIB-002** MUST: Start new domain model files with a standard import block: `use std::{borrow::Cow, cmp::Ordering, fmt::{Display, Formatter, Write}, ops::{Deref, Range}};`
- **R-STDLIB-003** SHOULD: Use `derive(Clone, Debug)` on domain structs by default; add `Default`, `PartialEq`, `Eq`, `PartialOrd`, `Ord` as semantically appropriate.
- **R-STDLIB-004** SHOULD: Prefer `std::borrow::Cow<'_, str>` over `String` for domain fields that are frequently borrowed but occasionally owned.
- **R-STDLIB-005** SHOULD: Implement `Display` trait for domain types that have canonical string representations; use `Debug` for diagnostic output only.
- **R-STDLIB-006** SHOULD: When representing text ranges or offsets, use `std::ops::Range<usize>` or `ruff_text_size::TextRange` (which wraps std types) for consistency with the ruff ecosystem.

### Verify

```bash
# Count occurrences of std library imports in domain model files
grep -r "use std::" crates/mdtest/src/*.rs | grep -E "(ops|fmt|borrow|cmp)" | wc -l

# Use ripgrep for more precise matching
rg "^use std::(ops|fmt|borrow|cmp)" crates/mdtest/src/ --count

# Run clippy with strict trait implementation checks
cargo clippy -- -W clippy::use_self -W clippy::missing_trait_methods
```

**Accept when:**
- All domain model files in crates/mdtest/src/ contain at least one import from std::{ops, fmt, borrow, or cmp}
- Grep verification commands return non-zero counts indicating presence of standard library imports
- Clippy passes without warnings about missing standard trait implementations on public domain types
- New domain model files include the standard import block from R-STDLIB-002
- Domain structs use appropriate derive macros as specified in R-STDLIB-003

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model modules must be audited for compliance with R-STDLIB-001 through R-STDLIB-006 before code review approval.
</enforcement>