# Standardize Rust Type Import Patterns for Secure Data Modeling: Modules Use Type

These rules are ALWAYS ACTIVE for all modules in the mdtest crate performing parsing, validation, or diagnostic operations, data structures that deserialize external configuration or test specifications, type definitions used in public API contracts and boundaries, and error handling and diagnostic reporting code paths.

### Rules

- **R-TYPE-001** MUST: Use explicit type imports from std library (std::fmt, std::ops, std::borrow) rather than glob imports in production code paths.
- **R-TYPE-002** MUST: Apply derive macros (Clone, Debug, Default, Deserialize) consistently to data structures handling external input.
- **R-TYPE-003** MUST: Import external crate types with specific type paths (ruff_db, ruff_source_file, ruff_text_size, ruff_python_ast, ruff_python_trivia, camino, colored, serde) to establish clear dependency boundaries.
- **R-TYPE-004** MAY: Use type aliases to simplify complex generic types while preserving explicit import declarations.
- **R-TYPE-005** MUST: Avoid glob imports (use module::*) in security-sensitive modules (validation, parsing, diagnostic handling).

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
- No glob imports appear in validation, parsing, or diagnostic handling modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All verify commands MUST execute successfully before accepting code changes in scope.
</enforcement>