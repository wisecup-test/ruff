# Adopt Rust Standard Library Types for Input Validation and Type Safety: Environment Variable Access

These rules are ALWAYS ACTIVE for all modules in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that handle input validation, environment variable access, and diagnostic data processing.

### Rules

- **R-ENV-001** SHOULD: Environment variable access SHOULD use std::env::var with explicit error handling to validate external input

### Verify

```bash
# Verify std::ops::Range usage for text range operations
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify std::fmt Display and Write trait usage
grep -r 'use std::fmt::{.*Display.*Write' crates/mdtest/src/ | wc -l

# Verify std::env::var with explicit error handling (no unwrap)
grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l
```

**Accept when:**
- All four core modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import and use std::ops::Range for text range operations
- All file path operations use camino::Utf8Path instead of std::path::Path
- All environment variable accesses use std::env::var with explicit error handling (no unwrap calls)
- All custom types implement std::fmt::Display for string formatting

<enforcement>
Claude Code MUST NOT skip or defer verification. All environment variable access patterns must be validated against the verify commands before accepting changes to input validation logic.
</enforcement>