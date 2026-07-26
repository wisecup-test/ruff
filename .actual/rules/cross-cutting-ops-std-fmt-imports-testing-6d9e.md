# Standardize std::ops and std::fmt Imports for Testing Mock Infrastructure: Testing Infrastructure Use

These rules are ALWAYS ACTIVE for all testing infrastructure modules within the mdtest crate, including lib.rs, diagnostic.rs, parser.rs, and matcher.rs, as well as snapshot testing and inline test result formatting code that integrates with ruff_db diagnostic types.

### Rules

- **R-STDOPS-001** SHOULD: Testing infrastructure SHOULD use std::borrow::Cow for zero-copy string handling in diagnostic messages and test output.
- **R-STDOPS-002** SHOULD: Import std::ops::Range and std::ops::Deref at the module level when working with diagnostic ranges or wrapper types.
- **R-STDOPS-003** SHOULD: Import std::fmt::{Display, Write, Formatter} together when implementing custom formatting for test diagnostics.
- **R-STDOPS-004** SHOULD: Use std::borrow::Cow for diagnostic messages that may be either owned or borrowed to minimize allocations.
- **R-STDOPS-005** MAY: Consider importing std::backtrace::BacktraceStatus in test failure paths for enhanced debugging information.

### Verify

```bash
# Verify consistent Range imports across testing modules
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify consistent Display imports across testing modules
grep -r 'use std::fmt::{.*Display' crates/mdtest/src/ | wc -l

# Run clippy to detect missing or inconsistent imports
cargo clippy --package mdtest -- -D warnings
```

**Accept when:**
- All testing modules in mdtest crate consistently import std::ops and std::fmt types according to the rules
- Clippy passes without warnings related to unused imports or missing trait implementations
- Diagnostic formatting and test result rendering functions correctly with standard trait implementations

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes to testing infrastructure imports.
</enforcement>