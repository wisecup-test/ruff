# Standardize std::backtrace and std::fmt for Test Mocking Infrastructure: Test Infrastructure Modules

These rules are ALWAYS ACTIVE for all files within crates/mdtest/src/ (lib.rs, parser.rs, matcher.rs) and related test infrastructure modules that implement error handling, diagnostic formatting, and snapshot comparison logic.

### Rules

- **R-MDTEST-001** MUST: Test infrastructure modules MUST import std::backtrace::BacktraceStatus for error context capture.
- **R-MDTEST-002** MUST: Custom diagnostic types MUST implement std::fmt::Display with consistent formatting using std::fmt::Write for buffer operations.
- **R-MDTEST-003** MUST: String data in snapshot comparison MUST use Cow<str> to avoid unnecessary allocations, with Cow::Borrowed for string slices from parsed source and Cow::Owned only when transformation is required.
- **R-MDTEST-004** SHOULD: Apply colored::Colorize methods consistently: .red() for errors, .yellow() for warnings, .green() for success.
- **R-MDTEST-005** SHOULD: Use .start() method for Range types when calculating offsets for diagnostic positioning and code block boundaries.

### Verify

```bash
# Verify std::backtrace::BacktraceStatus imports in core test modules
grep -r 'use std::backtrace::BacktraceStatus' crates/mdtest/src/

# Verify std::fmt imports for Display implementations
grep -r 'use std::fmt::{Display' crates/mdtest/src/

# Verify Cow usage for zero-copy string handling
grep -r 'use std::borrow::Cow' crates/mdtest/src/

# Run tests and verify colored output formatting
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
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for test infrastructure modules. CI build MUST fail if required std imports are missing. Code review MUST block merge if Display implementations are inconsistent or Cow usage patterns are misapplied.
</enforcement>