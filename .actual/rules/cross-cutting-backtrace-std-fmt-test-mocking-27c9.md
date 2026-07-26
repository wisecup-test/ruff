# Standardize std::backtrace and std::fmt for Test Mocking Infrastructure: Range Tracking Code

These rules are ALWAYS ACTIVE for all files within crates/mdtest/src/ (lib.rs, parser.rs, matcher.rs) and related test infrastructure modules that implement error handling, diagnostic formatting, and range tracking for the markdown-based testing framework.

### Rules

- **R-MDTEST-001** SHOULD: Range tracking for code blocks and diagnostics SHOULD use `.start()` method calls for consistent offset calculation.
- **R-MDTEST-002** SHOULD: Import `std::backtrace::BacktraceStatus` at module level in all test infrastructure files to enable consistent error context across test execution and parsing phases.
- **R-MDTEST-003** SHOULD: Implement `Display` trait for custom diagnostic types using `std::fmt::Write` for buffer operations to ensure consistent error representation.
- **R-MDTEST-004** SHOULD: Use `Cow::Borrowed` for string slices from parsed source and `Cow::Owned` only when transformation is required to minimize allocations during snapshot comparison and diagnostic filtering.
- **R-MDTEST-005** SHOULD: Apply `colored::Colorize` methods consistently: `.red()` for errors, `.yellow()` for warnings, `.green()` for success in terminal output.

### Verify

```bash
# Verify std::backtrace::BacktraceStatus imports
grep -r 'use std::backtrace::BacktraceStatus' crates/mdtest/src/

# Verify std::fmt::Display imports
grep -r 'use std::fmt::{Display' crates/mdtest/src/

# Verify std::borrow::Cow imports
grep -r 'use std::borrow::Cow' crates/mdtest/src/

# Verify test output formatting
cargo test --package mdtest -- --nocapture 2>&1 | grep -E '(error|warning|success)' | head -20

# Verify Range.start() usage in diagnostic code
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|position)'
```

**Accept when:**
- All three core test modules (lib.rs, parser.rs, matcher.rs) import `std::backtrace::BacktraceStatus`
- Custom diagnostic types implement `std::fmt::Display` with consistent formatting
- String data in snapshot comparison uses `Cow<str>` to avoid unnecessary allocations
- Test output includes colored terminal formatting using `colored::Colorize`
- Range offset calculations consistently use `.start()` method calls for diagnostic positioning and code block boundaries

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules when modifying test infrastructure modules. All five rules SHOULD be checked during code review and CI validation.
</enforcement>