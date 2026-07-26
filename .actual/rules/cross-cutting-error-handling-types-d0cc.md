# Standardize Rust Type Import Patterns for Secure Data Modeling: Error Handling Types

These rules are ALWAYS ACTIVE for all modules in the mdtest crate performing parsing, validation, diagnostic operations, or handling external input, particularly in security-sensitive code paths.

### Rules

- **R-ERR-001** MUST: Error handling types (std::backtrace::BacktraceStatus) MUST be imported explicitly in modules that perform diagnostic reporting.
- **R-ERR-002** SHOULD: Data structures deserializing external configuration or test specifications SHOULD derive Debug, Clone, and Deserialize traits consistently.
- **R-ERR-003** SHOULD: Type imports SHOULD follow ordering convention: std library first, external crates second, internal modules third.
- **R-ERR-004** MUST: Production code MUST NOT use glob imports (use module::*) for std::fmt, std::ops, std::borrow, or external crate types in validation and parsing modules.

### Verify

```bash
# Check for glob imports in production code (excluding tests)
grep -r 'use.*::\*' crates/mdtest/src/ | grep -v 'test' | wc -l | awk '{if ($1 == 0) print "PASS: No glob imports in production code"; else print "FAIL: Found " $1 " glob imports"}'

# Run clippy with wildcard_imports lint
cargo clippy -- -W clippy::wildcard_imports -D warnings 2>&1 | grep -q 'warning\|error' && echo 'FAIL: Clippy warnings found' || echo 'PASS: No wildcard import warnings'

# Verify Deserialize derives on external input structures
grep -r 'derive.*Deserialize' crates/mdtest/src/ | wc -l | awk '{if ($1 >= 3) print "PASS: Found " $1 " Deserialize derives"; else print "FAIL: Insufficient Deserialize usage"}'
```

**Accept when:**
- All modules in crates/mdtest/src/ use explicit type imports (no glob imports) for std::fmt, std::ops, std::borrow, and external crate types
- Clippy lints for wildcard_imports pass without warnings in production code paths
- Data structures handling external input consistently derive Debug, Clone, and Deserialize traits
- Error handling types are explicitly imported in diagnostic reporting modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All R-ERR rules must be checked before approving changes to modules in security-sensitive code paths (parsing, validation, diagnostic handling).
</enforcement>