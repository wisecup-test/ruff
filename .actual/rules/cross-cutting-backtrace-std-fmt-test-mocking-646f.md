# Standardize std::backtrace and std::fmt for Test Mocking Infrastructure: Diagnostic Error Types

These rules are ALWAYS ACTIVE for all files within crates/mdtest/src/ (lib.rs, parser.rs, matcher.rs) and any error types and diagnostic structures used in test execution, snapshot comparison, and code block parsing.

### Rules

- **R-MDTEST-001** MUST: Diagnostic and error types MUST implement std::fmt::Display and use std::fmt::Write for formatted output.
- **R-MDTEST-002** MUST: Import std::backtrace::BacktraceStatus at module level in all test infrastructure files.
- **R-MDTEST-003** MUST: Use Cow::Borrowed for string slices from parsed source and Cow::Owned only when transformation is required.
- **R-MDTEST-004** SHOULD: Apply colored::Colorize methods consistently: .red() for errors, .yellow() for warnings, .green() for success.
- **R-MDTEST-005** SHOULD: Use .start() method for Range types when calculating offsets for diagnostic positioning and code block boundaries.

### Verify

```bash
# Verify std::backtrace::BacktraceStatus imports across core modules
grep -r 'use std::backtrace::BacktraceStatus' crates/mdtest/src/

# Verify std::fmt::{Display, Write} imports
grep -r 'use std::fmt::{Display' crates/mdtest/src/

# Verify std::borrow::Cow imports
grep -r 'use std::borrow::Cow' crates/mdtest/src/

# Run tests and check for consistent error/warning/success output
cargo test --package mdtest -- --nocapture 2>&1 | grep -E '(error|warning|success)' | head -20

# Verify Display trait implementations with clippy
cargo clippy --package mdtest -- -D missing_docs
```

**Accept when:**
- All three core test modules (lib.rs, parser.rs, matcher.rs) import std::backtrace::BacktraceStatus
- Custom diagnostic types implement std::fmt::Display with consistent formatting
- String data in snapshot comparison uses Cow<str> to avoid unnecessary allocations
- Test output includes colored terminal formatting using colored::Colorize
- Range types use .start() method for offset calculations in diagnostic positioning

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for test infrastructure code within crates/mdtest/src/. Violations must be caught during code review and CI pipeline checks before merge.
</enforcement>