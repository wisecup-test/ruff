# Use TextRange.start() for Tracing Offset Calculations in Data Modeling: Diagnostic Position Modeling

These rules are ALWAYS ACTIVE for all offset extraction and diagnostic position modeling code in the mdtest crate, particularly in lib.rs, diagnostic.rs, parser.rs, and matcher.rs modules that work with ruff_text_size::TextRange and ruff_db diagnostic structures.

### Rules

- **R-DIAG-001** MUST: Use TextRange.start() method (not direct field access) when extracting zero-based text offsets from range structures for offset calculations.
- **R-DIAG-002** SHOULD: Use ruff_source_file::OneIndexed for line/column representation and convert to zero-based offsets via TextRange.start() when needed for diagnostic position modeling.
- **R-DIAG-003** MUST: Import ruff_text_size::TextRange in modules that perform offset calculations to establish consistent naming conventions.
- **R-DIAG-004** SHOULD: Cache start offsets in local variables when the same range is queried multiple times in tight loops, with inline comments clarifying intent.
- **R-DIAG-005** MUST: Avoid direct field access patterns (e.g., range.start, range.0) in offset calculation code paths; use .start() method instead.
- **R-DIAG-006** SHOULD: Document the distinction between zero-based TextRange offsets and one-based OneIndexed line/column numbers in module-level comments.
- **R-DIAG-007** MAY: Use .end() or .len() for end offset calculations or range length computations as appropriate; this rule applies only to .start() extraction.

### Verify

```bash
# Count .start() usage in offset calculation contexts
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify TextRange imports are present
rg 'use ruff_text_size::TextRange' crates/mdtest/src/

# Run test suite and check for position/offset/range output
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'offset\|position\|range'

# Check for direct field access violations
grep -rn 'range\.start[^(]\|range\.0' crates/mdtest/src/ | grep -v '//' || echo 'No direct field access violations found'
```

**Accept when:**
- All four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use .start() for offset extraction from range structures
- No direct field access patterns (e.g., range.start, range.0) are present in offset calculation code paths
- Test suite passes with correct line/column reporting in diagnostic output and GitHub annotations
- ruff_text_size::TextRange is imported in all modules performing offset calculations

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI validation. Violations must be flagged in PR comments requesting refactoring to use .start() method. Performance-critical exceptions require inline documentation and maintainer approval.
</enforcement>