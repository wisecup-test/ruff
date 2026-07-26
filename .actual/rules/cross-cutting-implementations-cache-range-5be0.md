# Standardize Tracing-Based Range Start Position Access in Public API Diagnostics: Implementations Cache Range

These rules are ALWAYS ACTIVE for all diagnostic modules in crates/mdtest/src/ (lib.rs, diagnostic.rs, parser.rs, matcher.rs) and public API functions exposing diagnostic operations (run, write_error, write_inconsistency, parse, match_file) that use ruff_db::diagnostic::Diagnostic and ruff_text_size::TextRange.

### Rules

- **R-25-001** MAY: Implementations MAY cache range start positions when accessed multiple times within the same diagnostic operation.

### Verify

```bash
# Verify .start() method usage across mdtest diagnostic modules
grep -r '\.start()' crates/mdtest/src/ | grep -E '(range|offset|diagnostic_range|backtick_offsets)' | wc -l

# Verify public API functions exist
grep -r 'pub fn' crates/mdtest/src/ | grep -E '(run|write_error|write_inconsistency|parse|match_file)' | wc -l

# Verify TextRange imports
grep -r 'use ruff_text_size::TextRange' crates/mdtest/src/ | wc -l
```

**Accept when:**
- All diagnostic modules (lib.rs, diagnostic.rs, parser.rs, matcher.rs) use .start() method for range position extraction
- Public API functions (run, write_error, write_inconsistency, parse, match_file) consistently invoke range.start() for position-sensitive operations
- At least 3 of 4 modules integrate tracing::error! logging with position data for failed diagnostic operations

<enforcement>
Claude Code MUST NOT skip or defer verification. Automated grep pattern checks in CI MUST verify .start() method usage across mdtest modules. Code review MUST require range.start() pattern for new diagnostic operations. Integration tests MUST validate position data consistency in public API responses.
</enforcement>