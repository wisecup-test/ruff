# Adopt Rust Standard Library Types for Input Validation and Type Safety: Lazy Initialization Use

These rules are ALWAYS ACTIVE for all modules in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that perform input validation, markdown file parsing, environment variable handling, and diagnostic data processing.

### Rules

- **R-STDLIB-001** MAY: Lazy initialization MAY use `std::sync::LazyLock` for thread-safe deferred validation of static data.

### Verify

```bash
# Verify LazyLock usage in validation contexts
grep -r 'std::sync::LazyLock' crates/mdtest/src/ | wc -l

# Verify std::ops::Range usage for text range operations
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify std::fmt Display/Write trait implementations
grep -r 'use std::fmt::{.*Display.*Write' crates/mdtest/src/ | wc -l

# Verify environment variable validation without unwrap
grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l
```

**Accept when:**
- `std::sync::LazyLock` is used for static validation data requiring thread-safe initialization
- All text range operations use `std::ops::Range` for automatic bounds checking
- All file path operations use `camino::Utf8Path` instead of `std::path::Path`
- All environment variable accesses use `std::env::var` with explicit error handling (no unwrap calls)
- All custom types implement `std::fmt::Display` for string formatting
- Lazy-initialized static data is validated before use in security-sensitive code paths

<enforcement>
Claude Code MUST NOT skip or defer verification. All four core modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) must demonstrate consistent adoption of std types for input validation. Violations detected by grep patterns must be addressed before code review approval.
</enforcement>