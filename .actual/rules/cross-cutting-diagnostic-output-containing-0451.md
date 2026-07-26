# Enforce Input Validation Using Rust Standard Library Types in Public API Surfaces: Diagnostic Output Containing

These rules are ALWAYS ACTIVE for all public API surfaces in lib.rs, diagnostic.rs, parser.rs, and matcher.rs that process external input from markdown test files, code blocks, file paths, and diagnostic data.

### Rules

- **R-DIAG-001** MUST: Diagnostic output containing user-provided data MUST use std::fmt traits (Display, Write) to prevent format string vulnerabilities.

### Verify

```bash
# Check for unvalidated string parameters in public APIs
grep -r 'pub fn.*(&str\|String)' crates/mdtest/src/*.rs | grep -v 'Utf8Path\|TextRange\|Cow' || echo 'No unvalidated string parameters in public APIs'

# Verify all env::var calls handle Result explicitly
grep -r 'env::var' crates/mdtest/src/*.rs | grep -v 'match\|unwrap_or\|ok()' || echo 'All env::var calls handle Result explicitly'

# Check for unsafe indexing or unwrapping in mdtest
cargo clippy -- -W clippy::indexing_slicing -W clippy::unwrap_used 2>&1 | grep -c 'crates/mdtest/src' || echo 'No unsafe indexing or unwrapping in mdtest'
```

**Accept when:**
- All public API functions accepting external input use validated types (Utf8Path, TextRange, OneIndexed, Cow) rather than raw String or &str
- Environment variable access uses explicit Result handling with validation before use
- Collection access in public APIs uses Option-returning methods (.get, .iter) rather than panicking operations
- Clippy lints for indexing_slicing and unwrap_used produce no warnings in mdtest crate
- Diagnostic output containing user-provided data uses std::fmt traits (Display, Write) to prevent format string vulnerabilities

<enforcement>
Clause Code MUST NOT skip or defer verification. All public API functions must be reviewed for compliance with R-DIAG-001 before merge. Security team must approve any exceptions to this rule.
</enforcement>