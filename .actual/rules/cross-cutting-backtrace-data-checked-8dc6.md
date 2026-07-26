# Adopt std Input Validation Pattern in Testing Infrastructure: Backtrace Data Checked

These rules are ALWAYS ACTIVE for all markdown parsing, diagnostic processing, pattern matching, and test execution code in the mdtest testing infrastructure that processes user-provided markdown files and embedded code blocks.

### Rules

- **R-BACKTRACE-001** MUST: All backtrace data MUST be checked using std::backtrace::BacktraceStatus before attempting to format or display.

### Verify

```bash
# Verify all environment variable reads are wrapped in Result handling
grep -r 'std::env::var' crates/mdtest/src/ | grep -v 'Result' | wc -l | grep '^0$'

# Verify all slice/collection indexing uses checked methods
grep -r '\.get(' crates/mdtest/src/ | grep -v 'unwrap_or\|ok_or\|?' | wc -l

# Run clippy with strict indexing and unwrap lints
cargo clippy --all-targets -- -D clippy::indexing_slicing -D clippy::unwrap_used
```

**Accept when:**
- All environment variable reads are wrapped in Result handling with validation
- All slice/collection indexing uses checked methods (.get()) or validated Range types
- Clippy passes with indexing_slicing and unwrap_used lints enabled
- All backtrace data is checked against BacktraceStatus before use
- Unit tests with malformed inputs verify panic-free error handling

<enforcement>
Clause R-BACKTRACE-001 verification is mandatory. Claude Code MUST NOT skip or defer verification of backtrace status checks before formatting or display operations. Code review MUST block merges if validation is missing for external inputs. CI build MUST fail if clippy lints detect unchecked indexing or unwrapping.
</enforcement>