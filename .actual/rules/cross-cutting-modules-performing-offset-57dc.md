# Use TextRange.start() for Tracing Offset Calculations in Data Modeling: Modules Performing Offset

These rules are ALWAYS ACTIVE for all offset calculation code in the mdtest crate, particularly in modules performing diagnostic range to line/column conversions, token range lookups, and error reporting that requires absolute text positions.

### Rules

- **R-OFFSET-001** SHOULD: Modules performing offset calculations SHOULD import ruff_text_size::TextRange and use its start() method rather than manual field access or arithmetic.

### Verify

```bash
# Count .start() usage in offset calculation contexts
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify TextRange imports are present
rg 'use ruff_text_size::TextRange' crates/mdtest/src/

# Run test suite and check for offset/position/range output
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'offset\|position\|range'
```

**Accept when:**
- All four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use .start() for offset extraction from range structures
- No direct field access patterns (e.g., range.start, range.0) are present in offset calculation code paths
- Test suite passes with correct line/column reporting in diagnostic output and GitHub annotations

<enforcement>
Claude Code MUST NOT skip or defer verification. All offset calculations must be reviewed for compliance with R-OFFSET-001 before accepting changes to mdtest crate modules.
</enforcement>