# Standardize Tracing-Based Range Start Position Access in Public API Diagnostics: Range Start Position

These rules are ALWAYS ACTIVE for all diagnostic modules in crates/mdtest/src/ (lib.rs, diagnostic.rs, parser.rs, matcher.rs) and public API functions exposing diagnostic operations (run, write_error, write_inconsistency, parse, match_file) that use ruff_db diagnostic infrastructure types.

### Rules

- **R-25-001** SHOULD: Range start position access SHOULD be paired with ruff_db diagnostic infrastructure types (Diagnostic, TextRange, OneIndexed) for consistency across all diagnostic modules.
- **R-25-002** SHOULD: Use .start() method invocation (not direct field access) for extracting range start positions from TextRange objects in public API diagnostic operations.
- **R-25-003** SHOULD: Integrate tracing::error! logging with position data for failed diagnostic operations to enable production observability.
- **R-25-004** SHOULD: For token navigation requiring position extraction, follow the two-stage pattern: parsed.tokens().token_range(diagnostic_range.start()).start().
- **R-25-005** SHOULD: Cache start positions in local variables when accessed multiple times within the same function scope to minimize repeated method invocations.
- **R-25-006** MAY: Implement position caching strategies in hot diagnostic paths if profiling measurements show performance overhead from repeated range.start() calls.

### Verify

```bash
# Verify .start() method usage across diagnostic modules
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify public API functions exist
grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|write_error|write_inconsistency|parse|match_file)' | wc -l

# Verify TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify tracing integration in diagnostic modules
grep -r 'tracing::error!' crates/mdtest/src/ | grep -E '(diagnostic|range|position)' | wc -l
```

**Accept when:**
- All diagnostic modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use .start() method for range position extraction
- Public API functions (run, write_error, write_inconsistency, parse, match_file) consistently invoke range.start() for position-sensitive operations
- At least 3 of 4 modules integrate tracing::error! logging with position data for failed diagnostic operations
- TextRange is imported from ruff_text_size in all modules implementing diagnostic operations

<enforcement>
Claude Code MUST NOT skip or defer verification. All diagnostic modules must demonstrate consistent .start() method usage and tracing integration before accepting changes to public API diagnostic operations.
</enforcement>