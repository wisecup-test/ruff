# Standardize std::backtrace and std::fmt for Test Mocking Infrastructure: Test Output Formatting

These rules are ALWAYS ACTIVE for all files within `crates/mdtest/src/` (lib.rs, parser.rs, matcher.rs) and any test infrastructure modules that implement error types, diagnostic structures, snapshot comparison logic, and code block parsing.

### Rules

- **R-MDTEST-001** MUST: Import `std::backtrace::BacktraceStatus` at module level in all test infrastructure files to enable consistent error context across test execution and parsing phases.
- **R-MDTEST-002** MUST: Implement `std::fmt::Display` trait for all custom diagnostic types using `std::fmt::Write` for buffer operations.
- **R-MDTEST-003** MUST: Use `std::borrow::Cow<str>` for string data in snapshot comparison and diagnostic filtering to avoid unnecessary allocations.
- **R-MDTEST-004** SHOULD: Test output formatting SHOULD integrate `colored::Colorize` for terminal presentation, applying methods consistently: `.red()` for errors, `.yellow()` for warnings, `.green()` for success.
- **R-MDTEST-005** MUST: Use `.start()` method for Range types when calculating offsets for diagnostic positioning and code block boundaries.
- **R-MDTEST-006** SHOULD: Prefer `Cow::Borrowed` for string slices from parsed source and use `Cow::Owned` only when transformation is required.

### Verify

```bash
# Verify std::backtrace::BacktraceStatus imports in core test modules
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
- All three core test modules (lib.rs, parser.rs, matcher.rs) import `std::backtrace::BacktraceStatus`
- Custom diagnostic types implement `std::fmt::Display` with consistent formatting
- String data in snapshot comparison uses `Cow<str>` to avoid unnecessary allocations
- Test output includes colored terminal formatting using `colored::Colorize`
- Range offset calculations use `.start()` method for diagnostic positioning
- No clippy warnings for missing Display trait implementations

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for test infrastructure code within scope. Violations must be caught during code review and CI pipeline checks before merge.
</enforcement>