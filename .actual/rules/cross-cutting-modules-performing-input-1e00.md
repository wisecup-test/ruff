# Standardize Rust Type Import Patterns for Secure Data Modeling: Modules Performing Input

These rules are ALWAYS ACTIVE for all modules in the mdtest crate performing parsing, validation, diagnostic operations, or handling external input.

### Rules

- **R-IMPORT-001** MUST: All modules performing input validation or parsing MUST use explicit type imports from std::fmt, std::ops, and std::borrow to ensure compile-time type safety.
- **R-IMPORT-002** MUST: Data structures that deserialize external configuration or test specifications MUST use explicit type imports from external crates (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) with specific type paths.
- **R-IMPORT-003** MUST: Type definitions used in public API contracts and boundaries MUST employ explicit imports rather than glob imports or implicit type resolution.
- **R-IMPORT-004** MUST: Error handling and diagnostic reporting code paths MUST use explicit type imports to maintain type safety across module boundaries.
- **R-IMPORT-005** SHOULD: Data structures handling external input SHOULD consistently derive Debug, Clone, Default, and Deserialize traits to establish uniform type behavior and serialization safety.
- **R-IMPORT-006** MAY: Internal helper functions with purely local scope MAY use less restrictive import patterns if they do not process external input.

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
- No glob imports appear in validation, parsing, or diagnostic modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST pass before accepting code changes in modules performing input validation or parsing.
</enforcement>