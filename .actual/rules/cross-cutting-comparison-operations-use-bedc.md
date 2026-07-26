# Adopt Rust Standard Library Types for Domain Model Imports: Comparison Operations Use

These rules are ALWAYS ACTIVE for all domain model files in crates/mdtest/src/ and new domain modeling code in Rust projects using the ruff_db ecosystem.

### Rules

- **R-STDLIB-001** SHOULD: Comparison operations SHOULD use std::cmp::Ordering for explicit ordering semantics in domain logic.

### Verify

```bash
# Verify std library imports are present in domain model files
grep -r "use std::" crates/mdtest/src/*.rs | grep -E "(ops|fmt|borrow|cmp)" | wc -l

# Alternative verification with ripgrep
rg "^use std::(ops|fmt|borrow|cmp)" crates/mdtest/src/ --count

# Check for missing standard trait implementations
cargo clippy -- -W clippy::use_self -W clippy::missing_trait_methods
```

**Accept when:**
- All domain model files in crates/mdtest/src/ contain at least one import from std::{ops, fmt, borrow, or cmp}
- Grep verification commands return non-zero counts indicating presence of standard library imports
- Clippy passes without warnings about missing standard trait implementations on public domain types
- New domain model files include a standard import block: `use std::{borrow::Cow, cmp::Ordering, fmt::{Display, Formatter, Write}, ops::{Deref, Range}}`

<enforcement>
Claude Code MUST NOT skip or defer verification. All domain model files must demonstrate consistent use of std library types for comparison operations and core primitives before code review approval.
</enforcement>