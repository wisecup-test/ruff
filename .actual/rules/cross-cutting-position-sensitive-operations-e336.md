# Standardize Tracing-Based Range Start Position Access in Public API Diagnostics: Position Sensitive Operations

These rules are ALWAYS ACTIVE for all diagnostic modules in crates/mdtest/src/ (lib.rs, diagnostic.rs, parser.rs, matcher.rs) and public API functions exposing position-sensitive diagnostic operations.

### Rules

- **R-25-001** MUST: Position-sensitive operations exposed through public API contracts (run, write_error, write_inconsistency, parse, match_file) MUST invoke range.start() for position extraction.
- **R-25-002** MUST: All modules implementing diagnostic operations MUST import ruff_text_size::TextRange and ruff_db::diagnostic::Diagnostic.
- **R-25-003** SHOULD: Integrate tracing::error! with position data for failed diagnostic operations (e.g., 'Failed to write updated inline snapshots in: {err}').
- **R-25-004** SHOULD: Cache start positions in local variables when accessed multiple times within the same function scope to avoid repeated method invocations.
- **R-25-005** SHOULD: For token navigation, follow the two-stage pattern: parsed.tokens().token_range(diagnostic_range.start()).start().
- **R-25-006** MAY: Implement position caching in hot diagnostic paths if profiling measurements show performance overhead from repeated range.start() calls.

### Verify

```bash
# Verify .start() method usage across mdtest modules
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify public API functions are defined
grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|write_error|write_inconsistency|parse|match_file)' | wc -l

# Verify TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l

# Verify tracing integration in diagnostic modules
grep -r 'tracing::error!' crates/mdtest/src/ | grep -E '(diagnostic|parser|matcher)' | wc -l
```

**Accept when:**
- All diagnostic modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use .start() method for range position extraction
- Public API functions (run, write_error, write_inconsistency, parse, match_file) consistently invoke range.start() for position-sensitive operations
- At least 3 of 4 modules integrate tracing::error! logging with position data for failed diagnostic operations
- ruff_text_size::TextRange is imported in all modules implementing diagnostic operations

<enforcement>
Claude Code MUST NOT skip or defer verification. CI build fails if new diagnostic code uses inconsistent position access patterns. Code review blocks merge if public API functions lack range.start() invocation. Runtime warnings logged via tracing::error! if position data validation fails.
</enforcement>