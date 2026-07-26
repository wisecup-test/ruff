# Use TextRange.start() for Tracing Offset Calculations in Data Modeling: Modules Cache Start

These rules are ALWAYS ACTIVE for all offset extraction and text range calculations in the mdtest crate modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) that interact with ruff_text_size::TextRange and ruff_db diagnostic structures.

### Rules

- **R-TEXTRANGE-001** MUST: Use the `.start()` method to extract text offsets from TextRange and range-like structures for all offset calculations, diagnostic range conversions, and position tracking operations.
- **R-TEXTRANGE-002** MAY: Cache start offsets in local variables when the same range is queried multiple times within a function scope to optimize repeated access patterns.
- **R-TEXTRANGE-003** MUST: Import ruff_text_size::TextRange in modules performing offset calculations to establish consistent naming conventions and type clarity.
- **R-TEXTRANGE-004** MUST NOT: Use direct field access (e.g., `range.start`, `range.0`) instead of the `.start()` method, as this breaks encapsulation and portability across different range type implementations.
- **R-TEXTRANGE-005** SHOULD: Add inline comments when caching start offsets (e.g., `let start_offset = range.start(); // Cache for multiple uses`) to clarify intent and distinguish from single-use calls.
- **R-TEXTRANGE-006** MUST: Document the distinction between zero-based TextRange offsets and one-based OneIndexed line/column numbers in module-level comments to prevent off-by-one errors.

### Verify

```bash
# Count .start() usage in offset calculation contexts
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify TextRange imports are present
rg 'use ruff_text_size::TextRange' crates/mdtest/src/

# Run test suite and check for position/offset correctness
cargo test --package mdtest -- --nocapture 2>&1 | grep -i 'offset\|position\|range'

# Scan for direct field access violations
grep -rn 'range\.start[^(]\|range\.0' crates/mdtest/src/ | grep -v '//' || echo 'No direct field access violations found'
```

**Accept when:**
- All four modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use `.start()` for offset extraction from range structures
- No direct field access patterns (e.g., `range.start`, `range.0`) are present in offset calculation code paths
- Test suite passes with correct line/column reporting in diagnostic output and GitHub annotations
- Cached start offsets include inline comments explaining their purpose
- Module-level documentation distinguishes zero-based offsets from one-based line/column numbers

<enforcement>
Claude Code MUST NOT skip or defer verification. All R-TEXTRANGE rules MUST be checked during code review and CI validation. Violations require refactoring to use `.start()` method instead of direct field access. Performance-critical exceptions require documented rationale and maintainer approval.
</enforcement>