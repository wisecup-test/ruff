# Standardize Rust Type Import Patterns for Secure Data Modeling: Modules Not Use

These rules are ALWAYS ACTIVE for all modules in the mdtest crate performing parsing, validation, or diagnostic operations, data structures that deserialize external configuration or test specifications, type definitions used in public API contracts and boundaries, and error handling and diagnostic reporting code paths.

### Rules

- **R-IMPORT-001** MUST_NOT: Modules MUST NOT use wildcard imports (use module::*) for types involved in security-sensitive operations or input validation.
- **R-IMPORT-002** MUST: All modules handling external input MUST use explicit type imports from std::fmt, std::ops, and std::borrow.
- **R-IMPORT-003** MUST: Data structures deserializing external configuration or test specifications MUST derive Debug, Clone, and Deserialize traits.
- **R-IMPORT-004** SHOULD: Import ordering SHOULD follow: std library first, external crates second, internal modules third.

### Verify

```bash
# Check for glob imports in production code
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
- Import declarations follow the standard ordering convention (std, external crates, internal modules)

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement. Violations block merge requests and trigger remediation tickets.
</enforcement>