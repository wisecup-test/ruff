# Adopt Rust Standard Library Types for Input Validation and Type Safety: String Data Use

These rules are ALWAYS ACTIVE for all files in the mdtest crate (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that process markdown test files, validate input from external sources, and handle diagnostic data.

### Rules

- **R-STD-001** SHOULD: String data SHOULD use std::borrow::Cow to minimize allocations while maintaining immutability guarantees.
- **R-STD-002** MUST: All file path operations MUST use camino::Utf8Path instead of std::path::Path to enforce UTF-8 validity at the type level.
- **R-STD-003** MUST: All text range operations MUST use std::ops::Range to leverage automatic bounds checking.
- **R-STD-004** MUST: All environment variable accesses MUST use std::env::var with explicit error handling (no unwrap calls).
- **R-STD-005** MUST: All custom types that require string formatting MUST implement std::fmt::Display.
- **R-STD-006** MUST: Static validation data requiring thread-safe initialization MUST use std::sync::LazyLock.
- **R-STD-007** MUST: All unsafe blocks in input validation paths MUST include documented safety invariants and require security team review.

### Verify

```bash
# Verify std::ops::Range usage for text range operations
grep -r 'use std::ops::{.*Range' crates/mdtest/src/ | wc -l

# Verify camino::Utf8Path usage for file paths
grep -r 'use camino::Utf8Path' crates/mdtest/src/ | wc -l

# Verify std::fmt Display and Write trait usage
grep -r 'use std::fmt::{.*Display.*Write' crates/mdtest/src/ | wc -l

# Verify environment variable accesses use explicit error handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v '.unwrap()' | wc -l

# Verify no raw pointer arithmetic in validation logic
grep -r 'as \*' crates/mdtest/src/ | grep -v 'unsafe' | wc -l
```

**Accept when:**
- All four core modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) import and use std::ops::Range for text range operations
- All file path operations use camino::Utf8Path instead of std::path::Path
- All environment variable accesses use std::env::var with explicit error handling (no unwrap calls)
- All custom types implement std::fmt::Display for string formatting
- No raw pointer arithmetic exists outside documented unsafe blocks
- All unsafe blocks in input validation paths include documented safety invariants

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval. Violations detected by CI grep patterns MUST block merge. Security team review is required for any exceptions in input validation paths.
</enforcement>