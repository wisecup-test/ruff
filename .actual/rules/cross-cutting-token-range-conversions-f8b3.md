# Use TextRange.start() for Tracing Offset Calculations in Data Modeling: Token Range Conversions

These rules are ALWAYS ACTIVE for all offset extraction and range conversion code in the mdtest crate, particularly in modules performing diagnostic position tracking, token range lookups, and error reporting.

### Rules

- **R-TEXTRANGE-001** MUST: Token range conversions using `parsed.tokens().token_range()` MUST extract the start offset via `.start()` on the resulting range.
- **R-TEXTRANGE-002** MUST: Use `.start()` method (not direct field access like `range.start` or `range.0`) for offset extraction from `ruff_text_size::TextRange` and `std::ops::Range` types.
- **R-TEXTRANGE-003** MUST: Import `ruff_text_size::TextRange` in modules performing offset calculations to establish consistent naming conventions.
- **R-TEXTRANGE-004** SHOULD: When converting diagnostic ranges to line/column positions, use `ruff_db::source::line_index` to obtain a `LineIndex`, then call `line_index.line_start()` with the result of `diagnostic_range.start()`.
- **R-TEXTRANGE-005** SHOULD: Cache start offsets in local variables when the same range is queried multiple times, with inline comments clarifying intent (e.g., `let start_offset = range.start(); // Cache for multiple uses`).
- **R-TEXTRANGE-006** MAY: Document exceptions to `.start()` usage in inline comments explaining performance-critical hot paths or alternative approaches.

### Verify

```bash
# Count .start() usage in offset calculation contexts
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify TextRange imports are present
rg 'use ruff_text_size::TextRange' crates/mdtest/src/

# Run test suite and check for offset/position/range output
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'offset\|position\|range'

# Check for direct field access patterns (should return empty)
grep -r 'range\.start[^(]\|range\.0' crates/mdtest/src/ | grep -v '//' || echo "No direct field access found"
```

**Accept when:**
- All four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use `.start()` for offset extraction from range structures
- No direct field access patterns (e.g., `range.start`, `range.0`) are present in offset calculation code paths
- Test suite passes with correct line/column reporting in diagnostic output and GitHub annotations
- `ruff_text_size::TextRange` is imported in all modules performing offset calculations

<enforcement>
Claude Code MUST NOT skip or defer verification. All four modules must demonstrate consistent `.start()` usage before accepting changes to offset calculation logic.
</enforcement>