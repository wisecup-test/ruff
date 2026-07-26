# Standardize std::ops and std::fmt Imports for Testing Mock Infrastructure: Diagnostic Formatting Implementations

These rules are ALWAYS ACTIVE for all testing infrastructure modules within the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) and any code implementing diagnostic formatting, range manipulation, or trait implementations for test result rendering.

### Rules

- **R-DIAG-001** MUST: Diagnostic formatting implementations MUST import `std::fmt::Display` and `std::fmt::Write` for custom error and test result rendering.
- **R-DIAG-002** MUST: Import `std::ops::Range` and `std::ops::Deref` at the module level when working with diagnostic ranges or wrapper types.
- **R-DIAG-003** SHOULD: Use `std::borrow::Cow` for diagnostic messages that may be either owned or borrowed to minimize allocations.
- **R-DIAG-004** MAY: Consider importing `std::backtrace::BacktraceStatus` in test failure paths for enhanced debugging information.

### Verify

```bash
# Count Range imports in mdtest testing infrastructure
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Count Display imports in mdtest testing infrastructure
grep -r 'use std::fmt::{.*Display' crates/mdtest/src/ | wc -l

# Run clippy to detect missing or inconsistent imports
cargo clippy --package mdtest -- -D warnings
```

**Accept when:**
- All testing modules in mdtest crate consistently import `std::ops` and `std::fmt` types according to the rules
- Clippy passes without warnings related to unused imports or missing trait implementations
- Diagnostic formatting and test result rendering functions correctly with standard trait implementations
- No glob imports (`use std::ops::*` or `use std::fmt::*`) are present in testing modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All diagnostic formatting implementations MUST be audited for compliance with R-DIAG-001 through R-DIAG-004 before code review approval.
</enforcement>