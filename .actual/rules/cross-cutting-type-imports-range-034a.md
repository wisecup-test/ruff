# Standardize Rust Type Import Patterns for Secure Data Modeling: Type Imports Range

These rules are ALWAYS ACTIVE for all modules in the mdtest crate performing parsing, validation, or diagnostic operations; data structures that deserialize external configuration or test specifications; type definitions used in public API contracts and boundaries; and error handling and diagnostic reporting code paths.

### Rules

- **R-TYPE-001** MUST: Type imports for range operations (std::ops::Range, ruff_text_size::TextRange) MUST be used explicitly rather than through glob imports to prevent type confusion.
- **R-TYPE-002** MUST: All modules handling external input or validation MUST use explicit type imports from std::fmt, std::ops, std::borrow, and external crate types instead of glob imports.
- **R-TYPE-003** MUST: Data structures that deserialize external configuration or test specifications MUST consistently derive Debug, Clone, and Deserialize traits.
- **R-TYPE-004** SHOULD: Import organization SHOULD follow the pattern: std library first, external crates second, internal modules third.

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
- Import declarations follow the standard ordering: std library, external crates, internal modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All R-TYPE rules MUST be verified before accepting code changes in security-sensitive modules. Violations in validation, parsing, or diagnostic code paths MUST block merge requests.
</enforcement>