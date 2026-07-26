# Use TextRange.start() for Tracing Offset Calculations in Data Modeling: Range Types Ruff

These rules are ALWAYS ACTIVE for all offset extraction and position calculation code in the mdtest crate, particularly in modules performing diagnostic range conversions, token lookups, and error reporting that require absolute text positions.

### Rules

- **R-RANGE-001** MUST: Range types from `ruff_text_size::TextRange` and `std::ops::Range` MUST be treated as half-open intervals [start, end) where `.start()` returns the inclusive beginning offset.
- **R-RANGE-002** MUST: Use the `.start()` method (not direct field access like `range.start` or `range.0`) when extracting text offsets from range structures for offset calculations in lib.rs, diagnostic.rs, parser.rs, and matcher.rs.
- **R-RANGE-003** SHOULD: Import `ruff_text_size::TextRange` in modules that perform offset calculations to establish consistent naming conventions, even when also using `std::ops::Range`.
- **R-RANGE-004** SHOULD: Add inline comments when caching start offsets (e.g., `let start_offset = range.start(); // Cache for multiple uses`) to clarify intent and distinguish from other range operations.
- **R-RANGE-005** SHOULD: When converting diagnostic ranges to line/column positions, use `ruff_db::source::line_index` to obtain a `LineIndex`, then call `line_index.line_start()` with the result of `diagnostic_range.start()`.
- **R-RANGE-006** MAY: Cache start offsets in local variables when the same range is queried multiple times in tight loops to avoid repeated `.start()` calls.

### Verify

```bash
# Count .start() usage in offset calculation contexts
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify TextRange imports are present
rg 'use ruff_text_size::TextRange' crates/mdtest/src/

# Run test suite and check for offset/position/range output
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'offset\|position\|range'

# Check for direct field access patterns that violate R-RANGE-002
grep -rn 'range\.start[^(]\|range\.0' crates/mdtest/src/ | grep -v '//' || echo "No direct field access violations found"
```

**Accept when:**
- All four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use `.start()` for offset extraction from range structures
- No direct field access patterns (e.g., `range.start`, `range.0`) are present in offset calculation code paths
- Test suite passes with correct line/column reporting in diagnostic output and GitHub annotations
- `ruff_text_size::TextRange` imports are present in modules performing offset calculations
- Inline comments clarify intent when start offsets are cached for reuse

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All offset extraction code MUST use `.start()` method calls. Direct field access violations MUST be flagged and corrected before merge.
</enforcement>