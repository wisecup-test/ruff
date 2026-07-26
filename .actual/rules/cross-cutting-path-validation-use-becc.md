# Adopt Rust Standard Library Types for Input Validation and Type Safety: Path Validation Use

These rules are ALWAYS ACTIVE for all input validation and path handling code in the mdtest crate, particularly in lib.rs, diagnostic.rs, parser.rs, and matcher.rs modules.

### Rules

- **R-STDLIB-001** MUST: Path validation MUST use camino::Utf8Path to enforce UTF-8 validity and prevent path traversal vulnerabilities.
- **R-STDLIB-002** MUST: All file path operations MUST use camino::Utf8Path instead of std::path::Path.
- **R-STDLIB-003** MUST: All text range operations MUST use std::ops::Range to leverage automatic bounds checking.
- **R-STDLIB-004** MUST: All environment variable accesses MUST use std::env::var with explicit error handling (no unwrap calls).
- **R-STDLIB-005** MUST: All custom types that require string formatting MUST implement std::fmt::Display.
- **R-STDLIB-006** SHOULD: Use std::borrow::Cow for string data that may be borrowed or owned to optimize allocation patterns.
- **R-STDLIB-007** SHOULD: Leverage std::sync::LazyLock for static validation data that requires thread-safe initialization.

### Verify

```bash
# Verify std::ops::Range usage for text range operations
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify camino::Utf8Path usage for all file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify std::fmt Display and Write trait implementations
grep -r 'use std::fmt::{.*Display.*Write' crates/mdtest/src/ | wc -l

# Verify environment variable accesses use explicit error handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l

# Verify no raw pointer arithmetic in validation paths
grep -r 'unsafe.*ptr' crates/mdtest/src/ | grep -E '(parser|diagnostic|matcher|lib)\.rs' | wc -l
```

**Accept when:**
- All four core modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import and use std::ops::Range for text range operations
- All file path operations use camino::Utf8Path instead of std::path::Path
- All environment variable accesses use std::env::var with explicit error handling (no unwrap calls)
- All custom types implement std::fmt::Display for string formatting
- No raw pointer arithmetic or manual bounds checking exists in input validation code paths
- All unsafe blocks in validation logic include documented safety invariants

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All input validation code MUST conform to R-STDLIB-001 through R-STDLIB-005 before merge. Violations in security-sensitive paths block code review.
</enforcement>