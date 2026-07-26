# Standardize Rust Type Import Patterns for Secure Data Modeling: Modules Use Std

These rules are ALWAYS ACTIVE for all modules in the mdtest crate performing parsing, validation, diagnostic operations, and data structures that deserialize external configuration or test specifications.

### Rules

- **R-IMPORT-001** SHOULD: Modules SHOULD use std::borrow::Cow for string handling to minimize allocations while maintaining type safety.
- **R-IMPORT-002** MUST: All modules in security-sensitive contexts (parsing, validation, diagnostic handling) MUST use explicit type imports from std library (std::fmt, std::ops, std::borrow) rather than glob imports.
- **R-IMPORT-003** MUST: Data structures handling external input MUST consistently derive Debug, Clone, and Deserialize traits.
- **R-IMPORT-004** SHOULD: Import organization SHOULD follow the pattern: std library first, external crates second, internal modules third.
- **R-IMPORT-005** MUST: Production code MUST NOT use wildcard imports (use module::*) in validation, parsing, or diagnostic modules.

### Verify

```bash
# Check for glob imports in production code (excluding tests)
grep -r 'use.*::\*' crates/mdtest/src/ | grep -v 'test' | wc -l | awk '{if ($1 == 0) print "PASS: No glob imports in production code"; else print "FAIL: Found " $1 " glob imports"}'

# Run clippy with wildcard_imports lint
cargo clippy -- -W clippy::wildcard_imports -D warnings 2>&1 | grep -q 'warning\|error' && echo 'FAIL: Clippy warnings found' || echo 'PASS: No wildcard import warnings'

# Verify Deserialize derives on data structures
grep -r 'derive.*Deserialize' crates/mdtest/src/ | wc -l | awk '{if ($1 >= 3) print "PASS: Found " $1 " Deserialize derives"; else print "FAIL: Insufficient Deserialize usage"}'
```

**Accept when:**
- All modules in crates/mdtest/src/ use explicit type imports (no glob imports) for std::fmt, std::ops, std::borrow, and external crate types
- Clippy lints for wildcard_imports pass without warnings in production code paths
- Data structures handling external input consistently derive Debug, Clone, and Deserialize traits
- Import declarations follow the established ordering pattern (std, external crates, internal modules)

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST pass before accepting changes to modules in scope. Code review MUST check for explicit imports in security-sensitive modules. CI pipeline MUST fail on clippy warnings related to wildcard imports in production code.
</enforcement>