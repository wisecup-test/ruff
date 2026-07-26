# Standardize std::backtrace and std::fmt for Test Mocking Infrastructure: Test Modules Use

These rules are ALWAYS ACTIVE for all files within crates/mdtest/src/ (lib.rs, parser.rs, matcher.rs) and related test infrastructure modules that implement error handling, diagnostic formatting, and snapshot comparison logic.

### Rules

- **R-MDTEST-001** MAY: Test modules MAY use std::sync::LazyLock for compiled regex patterns and other static test fixtures.
- **R-MDTEST-002** MUST: Import std::backtrace::BacktraceStatus at module level in all test infrastructure files for consistent error context capture.
- **R-MDTEST-003** MUST: Implement Display trait for custom diagnostic types using std::fmt::Write for buffer operations.
- **R-MDTEST-004** SHOULD: Use Cow::Borrowed for string slices from parsed source and Cow::Owned only when transformation is required to minimize allocations during snapshot comparison.
- **R-MDTEST-005** SHOULD: Apply colored::Colorize methods consistently: .red() for errors, .yellow() for warnings, .green() for success in terminal output.
- **R-MDTEST-006** SHOULD: Use .start() method for Range types when calculating offsets for diagnostic positioning and code block boundaries.

### Verify

```bash
# Verify required imports are present in core test modules
grep -r 'use std::backtrace::BacktraceStatus' crates/mdtest/src/
grep -r 'use std::fmt::{Display' crates/mdtest/src/
grep -r 'use std::borrow::Cow' crates/mdtest/src/

# Verify test output includes colored formatting and consistent error reporting
cargo test --package mdtest -- --nocapture 2>&1 | grep -E '(error|warning|success)' | head -20

# Verify LazyLock usage for static fixtures
grep -r 'std::sync::LazyLock' crates/mdtest/src/
```

**Accept when:**
- All three core test modules (lib.rs, parser.rs, matcher.rs) import std::backtrace::BacktraceStatus
- Custom diagnostic types implement std::fmt::Display with consistent formatting
- String data in snapshot comparison uses Cow<str> to avoid unnecessary allocations
- Test output includes colored terminal formatting using colored::Colorize
- Static regex patterns and test fixtures use std::sync::LazyLock where applicable

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for test infrastructure modules. Violations must be caught during code review and CI pipeline checks before merge.
</enforcement>