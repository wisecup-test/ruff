# Use TextRange.start() for Tracing Offset Calculations in Data Modeling: Text Offset Extraction

These rules are ALWAYS ACTIVE for all offset extraction and position calculation code in the mdtest crate, particularly in modules performing diagnostic range conversions, token lookups, and tracing output formatting.

### Rules

- **R-OFFSET-001** MUST: Text offset extraction from range structures MUST use the `.start()` method when calculating absolute positions for tracing, diagnostics, or token range lookups.
- **R-OFFSET-002** MUST: Diagnostic range to line/column conversions MUST use `.start()` to obtain the absolute offset before passing to line index lookups.
- **R-OFFSET-003** MUST: Token range lookups MUST use the pattern `parsed.tokens().token_range(diagnostic_range.start()).start()` to extract token-relative offsets.
- **R-OFFSET-004** SHOULD: Cache start offsets in local variables when the same range is queried multiple times, with inline comments clarifying intent (e.g., `let start_offset = range.start(); // Cache for multiple uses`).
- **R-OFFSET-005** MUST NOT: Direct field access patterns (e.g., `range.start`, `range.0`) MUST NOT be used for offset extraction; use the `.start()` method instead.
- **R-OFFSET-006** SHOULD: Import `ruff_text_size::TextRange` in modules performing offset calculations to establish consistent naming conventions, even when using `std::ops::Range`.

### Verify

```bash
# Count .start() usage in offset calculation contexts
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify TextRange imports are present
rg 'use ruff_text_size::TextRange' crates/mdtest/src/

# Run test suite and check for offset/position/range output
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'offset\|position\|range'

# Scan for direct field access violations
grep -rn 'range\.start[^(]\|range\.0' crates/mdtest/src/ | grep -v '//' || echo "No direct field access violations found"
```

**Accept when:**
- All four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use `.start()` for offset extraction from range structures
- No direct field access patterns (e.g., `range.start`, `range.0`) are present in offset calculation code paths
- Test suite passes with correct line/column reporting in diagnostic output and GitHub annotations
- `ruff_text_size::TextRange` imports are present in modules performing offset calculations
- Cached start offsets include inline comments explaining the caching rationale

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All offset extraction code MUST conform to R-OFFSET-001 through R-OFFSET-006. Violations discovered during code review MUST be flagged for refactoring before merge.
</enforcement>