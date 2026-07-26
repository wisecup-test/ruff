# Adopt Rust Standard Library Types for Input Validation and Type Safety: Comparison Operations Use

These rules are ALWAYS ACTIVE for all files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that perform input validation, comparison operations, and type-safe processing of markdown test files, environment variables, and diagnostic data.

### Rules

- **R-STDLIB-001** SHOULD: Comparison operations SHOULD use std::cmp::Ordering to ensure consistent and type-safe ordering semantics across all validation and diagnostic code paths.

### Verify

```bash
# Verify std::cmp::Ordering usage in comparison operations
grep -r 'use std::cmp::Ordering' crates/mdtest/src/ | wc -l

# Verify std::ops::Range usage for text range operations
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify environment variable validation without unwrap
grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l
```

**Accept when:**
- All comparison operations in lib.rs, diagnostic.rs, parser.rs, and matcher.rs use std::cmp::Ordering for type-safe ordering semantics
- All text range operations use std::ops::Range to leverage automatic bounds checking
- All file path operations use camino::Utf8Path instead of std::path::Path to enforce UTF-8 validity
- All environment variable accesses use std::env::var with explicit error handling (no unwrap calls)
- All custom types implement std::fmt::Display for string formatting

<enforcement>
Claude Code MUST NOT skip or defer verification of std::cmp::Ordering usage in comparison operations. All comparison logic must be validated against the verify commands before accepting changes to input validation or diagnostic code paths.
</enforcement>