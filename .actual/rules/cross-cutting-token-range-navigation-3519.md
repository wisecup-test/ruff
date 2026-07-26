# Standardize Tracing-Based Range Start Position Access in Public API Diagnostics: Token Range Navigation

These rules are ALWAYS ACTIVE for all diagnostic modules in crates/mdtest/src/ (lib.rs, diagnostic.rs, parser.rs, matcher.rs) and public API functions exposing diagnostic operations (run, write_error, write_inconsistency, parse, match_file) that use ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange.

### Rules

- **R-25-001** MUST: Token range navigation using `parsed.tokens().token_range(diagnostic_range.start()).start()` MUST follow the two-stage start() invocation pattern for all range position extraction in diagnostic operations.
- **R-25-002** MUST: All diagnostic modules implementing position-sensitive operations MUST import ruff_text_size::TextRange and ruff_db::diagnostic::Diagnostic.
- **R-25-003** MUST: Public API functions exposing diagnostic operations MUST consistently invoke range.start() for position-sensitive operations and integrate tracing::error! logging with position data for failed operations.
- **R-25-004** SHOULD: Cache start positions in local variables when accessed multiple times within the same function scope to avoid repeated method invocations.
- **R-25-005** SHOULD: Use context-appropriate range variable names (edit.range.start(), diagnostic_range.start(), backtick_offsets.start(), or offsets.start()) depending on operation context.
- **R-25-006** MAY: Implement position caching strategies in hot diagnostic paths if profiling measurements show performance overhead from repeated range.start() calls.

### Verify

```bash
# Verify .start() method usage across mdtest diagnostic modules
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify public API functions are present
grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|write_error|write_inconsistency|parse|match_file)' | wc -l

# Verify TextRange imports in diagnostic modules
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify tracing integration in diagnostic modules
grep -r 'tracing::error!' crates/mdtest/src/ | grep -E '(diagnostic|range|position)' | wc -l
```

**Accept when:**
- All diagnostic modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use .start() method for range position extraction
- Public API functions (run, write_error, write_inconsistency, parse, match_file) consistently invoke range.start() for position-sensitive operations
- At least 3 of 4 modules integrate tracing::error! logging with position data for failed diagnostic operations
- No diagnostic code uses direct field access (range.start) or alternative position access patterns (begin(), offset()) inconsistently

<enforcement>
Claude Code MUST NOT skip or defer verification. CI build MUST fail if new diagnostic code uses inconsistent position access patterns. Code review MUST block merge if public API functions lack range.start() invocation. Runtime warnings MUST be logged via tracing::error! if position data validation fails.
</enforcement>