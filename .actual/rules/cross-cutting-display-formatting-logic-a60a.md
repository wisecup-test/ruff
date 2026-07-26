# Adopt Rust Standard Library Types for Domain Model Imports: Display Formatting Logic

These rules are ALWAYS ACTIVE for all domain model files in crates/mdtest/src/ that define domain models, diagnostics, parsers, or matchers, and for new domain modeling code in Rust projects using the ruff_db ecosystem.

### Rules

- **R-STDLIB-001** MUST: Display and formatting logic MUST use `std::fmt::{Display, Write, Formatter}` traits rather than custom string conversion functions.

### Verify

```bash
# Verify standard library imports are present in domain model files
grep -r "use std::" crates/mdtest/src/*.rs | grep -E "(ops|fmt|borrow|cmp)" | wc -l

# Alternative verification with ripgrep
rg "^use std::(ops|fmt|borrow|cmp)" crates/mdtest/src/ --count

# Check for missing trait implementations
cargo clippy -- -W clippy::use_self -W clippy::missing_trait_methods
```

**Accept when:**
- All domain model files in crates/mdtest/src/ contain at least one import from `std::{ops, fmt, borrow, or cmp}`
- Grep/ripgrep verification commands return non-zero counts indicating presence of standard library imports
- Clippy passes without warnings about missing standard trait implementations on public domain types
- New domain model files include a standard import block: `use std::{borrow::Cow, cmp::Ordering, fmt::{Display, Formatter, Write}, ops::{Deref, Range}}`
- Display trait is implemented for domain types that have canonical string representations

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review MUST block merges if custom string conversion functions are used instead of std::fmt traits. CI pipeline MUST fail if new domain model files lack std library imports for core primitives.
</enforcement>