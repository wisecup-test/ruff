# Adopt Rust Standard Library Types for Input Validation and Type Safety: String Formatting Operations

These rules are ALWAYS ACTIVE for all files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that process markdown test files, validate input from external sources, and perform string formatting operations.

### Rules

- **R-STD-FMT-001** MUST: String formatting operations MUST use std::fmt::Display and std::fmt::Write to prevent format string vulnerabilities.
- **R-STD-PATH-002** MUST: All file path operations MUST use camino::Utf8Path instead of std::path::Path to enforce UTF-8 validity at the type level.
- **R-STD-RANGE-003** MUST: All text range operations MUST be wrapped in std::ops::Range to leverage automatic bounds checking.
- **R-STD-ENV-004** MUST: All environment variable accesses MUST use std::env::var with explicit error handling (no unwrap calls).
- **R-STD-CUSTOM-005** MUST: All custom types that require string formatting MUST implement std::fmt::Display.
- **R-STD-COW-006** SHOULD: Use std::borrow::Cow for string data that may be borrowed or owned to optimize allocation patterns.
- **R-STD-LAZY-007** SHOULD: Use std::sync::LazyLock for static validation data that requires thread-safe initialization.

### Verify

```bash
# Verify std::ops::Range usage for text range operations
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify std::fmt::Display and Write usage
grep -r 'use std::fmt::{.*Display.*Write' crates/mdtest/src/ | wc -l

# Verify environment variable handling without unwrap
grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l
```

**Accept when:**
- All four core modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import and use std::ops::Range for text range operations
- All file path operations use camino::Utf8Path instead of std::path::Path
- All environment variable accesses use std::env::var with explicit error handling (no unwrap calls)
- All custom types implement std::fmt::Display for string formatting
- No format string vulnerabilities are present in string formatting code paths

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All string formatting operations in input validation paths MUST use std library types. Code review MUST verify std type usage before merge. CI pipeline MUST fail if grep verification commands detect missing std type usage in new code.
</enforcement>