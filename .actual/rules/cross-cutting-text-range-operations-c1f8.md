# Adopt Rust Standard Library Types for Input Validation and Type Safety: Text Range Operations

These rules are ALWAYS ACTIVE for all input validation, text range operations, and diagnostic data handling in the mdtest crate across lib.rs, diagnostic.rs, parser.rs, and matcher.rs.

### Rules

- **R-STDLIB-001** MUST: All text range operations MUST use `std::ops::Range` and `std::ops::Deref` to ensure bounds checking and prevent out-of-bounds access.
- **R-STDLIB-002** MUST: All file path operations MUST use `camino::Utf8Path` instead of `std::path::Path` to enforce UTF-8 validity at the type level.
- **R-STDLIB-003** MUST: All environment variable accesses MUST use `std::env::var` with explicit error handling (no `.unwrap()` calls).
- **R-STDLIB-004** MUST: All custom types that require string formatting MUST implement `std::fmt::Display`.
- **R-STDLIB-005** SHOULD: Use `std::borrow::Cow` for string data that may be borrowed or owned to optimize allocation patterns.
- **R-STDLIB-006** SHOULD: Use `std::sync::LazyLock` for static validation data that requires thread-safe initialization.

### Verify

```bash
# Verify std::ops::Range usage in text range operations
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify std::fmt Display and Write trait usage
grep -r 'use std::fmt::{.*Display.*Write' crates/mdtest/src/ | wc -l

# Verify environment variable accesses use explicit error handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l
```

**Accept when:**
- All four core modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import and use `std::ops::Range` for text range operations
- All file path operations use `camino::Utf8Path` instead of `std::path::Path`
- All environment variable accesses use `std::env::var` with explicit error handling (no unwrap calls)
- All custom types implement `std::fmt::Display` for string formatting

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All input validation code paths must demonstrate compliance with R-STDLIB-001 through R-STDLIB-004 before acceptance. Violations in security-sensitive code paths must be escalated for security review.
</enforcement>