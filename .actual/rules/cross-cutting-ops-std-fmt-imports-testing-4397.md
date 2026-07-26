# Standardize std::ops and std::fmt Imports for Testing Mock Infrastructure: Testing Modules Import

These rules are ALWAYS ACTIVE for all testing modules within the mdtest crate and testing infrastructure that integrates with ruff_db diagnostic types, snapshot testing, and diagnostic rendering implementations.

### Rules

- **R-MDTEST-001** MUST: Testing modules MUST import std::fmt::Formatter when implementing custom Display or Debug traits for test diagnostics.
- **R-MDTEST-002** MUST: Import std::ops::Range and std::ops::Deref at the module level when working with diagnostic ranges or wrapper types.
- **R-MDTEST-003** MUST: Import std::fmt::{Display, Write, Formatter} together when implementing custom formatting for test diagnostics.
- **R-MDTEST-004** SHOULD: Use std::borrow::Cow for diagnostic messages that may be either owned or borrowed to minimize allocations.
- **R-MDTEST-005** MAY: Consider importing std::backtrace::BacktraceStatus in test failure paths for enhanced debugging information.

### Verify

```bash
# Verify consistent std::ops imports across testing modules
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify consistent std::fmt imports across testing modules
grep -r 'use std::fmt::{.*Display' crates/mdtest/src/ | wc -l

# Run clippy to detect missing or inconsistent imports
cargo clippy --package mdtest -- -D warnings
```

**Accept when:**
- All testing modules in mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) consistently import std::ops and std::fmt types according to the rules
- Clippy passes without warnings related to unused imports or missing trait implementations
- Diagnostic formatting and test result rendering functions correctly with standard trait implementations
- No glob imports (use std::ops::*, use std::fmt::*) are present in testing modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All testing modules must pass clippy checks and demonstrate consistent import patterns before acceptance.
</enforcement>