# Adopt Rust Standard Library Types for Domain Model Imports: Derive Macros Used

These rules are ALWAYS ACTIVE for all domain model files in crates/mdtest/src/ and new domain modeling code in Rust projects using the ruff_db ecosystem.

### Rules

- **R-STDLIB-001** SHOULD: Derive macros SHOULD be used for standard traits (Clone, Debug, Default) on domain model structs to maintain consistency.
- **R-STDLIB-002** SHOULD: Prefer std::borrow::Cow<'_, str> over String for domain fields that are frequently borrowed but occasionally owned.
- **R-STDLIB-003** SHOULD: Implement Display trait for domain types that have canonical string representations; use Debug for diagnostic output only.
- **R-STDLIB-004** SHOULD: When representing text ranges or offsets, use std::ops::Range<usize> or ruff_text_size::TextRange (which wraps std types) for consistency with the ruff ecosystem.
- **R-STDLIB-005** MUST: Do not introduce custom domain-specific types for modeling primitives (custom Range, custom Display, custom Cow equivalents) without architecture review approval and documented exception.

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
- All domain model files in crates/mdtest/src/ contain at least one import from std::{ops, fmt, borrow, or cmp}
- Grep verification commands return non-zero counts indicating presence of standard library imports
- Clippy passes without warnings about missing standard trait implementations on public domain types
- New domain model structs use derive(Clone, Debug) by default with additional derives (Default, PartialEq, Eq, PartialOrd, Ord) as semantically appropriate

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review MUST block merge if custom types are introduced without architecture review approval. CI pipeline MUST fail if new domain model files lack std library imports for core primitives.
</enforcement>