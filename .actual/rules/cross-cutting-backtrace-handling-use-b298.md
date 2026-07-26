# Adopt Rust Standard Library Types for Input Validation and Type Safety: Backtrace Handling Use

These rules are ALWAYS ACTIVE for all input validation and diagnostic handling code in the mdtest crate, particularly in lib.rs, diagnostic.rs, parser.rs, and matcher.rs modules that process markdown files, environment variables, and diagnostic data.

### Rules

- **R-BACKTRACE-001** MUST: Backtrace handling MUST use std::backtrace::BacktraceStatus to safely capture and validate error context.
- **R-BACKTRACE-002** MUST: All file path operations MUST use camino::Utf8Path instead of std::path::Path to enforce UTF-8 validity at the type level.
- **R-BACKTRACE-003** MUST: All text range operations MUST be wrapped in std::ops::Range to leverage automatic bounds checking.
- **R-BACKTRACE-004** MUST: All environment variable accesses MUST use std::env::var with explicit error handling (no unwrap calls).
- **R-BACKTRACE-005** MUST: All custom types that require string formatting MUST implement std::fmt::Display and std::fmt::Write traits.
- **R-BACKTRACE-006** SHOULD: Use std::borrow::Cow for string data that may be borrowed or owned to optimize allocation patterns.
- **R-BACKTRACE-007** SHOULD: Leverage std::sync::LazyLock for static validation data that requires thread-safe initialization.

### Verify

```bash
# Verify std::ops::Range usage for text range operations
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify std::fmt Display and Write trait usage
grep -r 'use std::fmt::{.*Display.*Write' crates/mdtest/src/ | wc -l

# Verify environment variable handling without unwrap
grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l

# Verify no raw pointer arithmetic in validation paths
grep -r 'unsafe.*ptr' crates/mdtest/src/ | grep -E '(diagnostic|parser|matcher|lib)\.rs' | wc -l
```

**Accept when:**
- All four core modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import and use std::ops::Range for text range operations
- All file path operations use camino::Utf8Path instead of std::path::Path
- All environment variable accesses use std::env::var with explicit error handling (no unwrap calls)
- All custom types implement std::fmt::Display for string formatting
- No raw pointer arithmetic or manual bounds checking exists in input validation code paths
- std::backtrace::BacktraceStatus is used for all backtrace capture and validation

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All input validation code must be reviewed against R-BACKTRACE-001 through R-BACKTRACE-007 before acceptance. Violations in security-sensitive paths require security team review and documented compensating controls.
</enforcement>