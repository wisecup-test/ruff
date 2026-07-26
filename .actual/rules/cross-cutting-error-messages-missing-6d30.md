# Use .get() Method Pattern for Safe External Data Access in Testing Infrastructure: Error Messages Missing

These rules are ALWAYS ACTIVE for all code accessing external data structures in the mdtest testing infrastructure, including code block access by index, directive lookup by key, file reference access by index, diagnostic filtering operations, and snapshot validation.

### Rules

- **R-SAFE-001** MUST: Use `.get()` method pattern (returning `Option`) for all external data collection access including `code_blocks`, `directives`, and `files` rather than direct indexing operators.
- **R-SAFE-002** MUST: Never use `unwrap()` or `expect()` on external data collection access results without explicit error handling and logging.
- **R-SAFE-003** SHOULD: Error messages for missing external data SHOULD include context about what was requested (index, key, directive name) to aid debugging.
- **R-SAFE-004** SHOULD: Use descriptive variable names for `Option` results (e.g., `maybe_block`, `directive_opt`) to signal `None`-handling requirement.
- **R-SAFE-005** SHOULD: Prefer `match` expressions over `if-let` when `None` case requires error reporting to make both paths explicit.
- **R-SAFE-006** MAY: Wrap common access patterns (e.g., `get_code_block_at_index`) in helper methods that standardize error messages and context inclusion.

### Verify

```bash
# Count .get() usage on external data structures
grep -r '\.get(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)' | wc -l

# Verify no unwrap/expect on external data access
! grep -r 'unwrap()\|expect(' crates/mdtest/src/ | grep -E '(code_blocks|directives|files)'

# Check clippy indexing_slicing warnings
cargo clippy -- -W clippy::indexing_slicing 2>&1 | grep -c 'crates/mdtest/src/'
```

**Accept when:**
- All external data collection access (`code_blocks`, `directives`, `files`) uses `.get()` method returning `Option`
- No `unwrap()` or `expect()` calls exist on external data collection access results
- Clippy `indexing_slicing` warnings are zero for mdtest crate source files
- Error messages for missing external data include context (index, key, or directive name)
- Exception cases are documented in code comments explaining why data existence is guaranteed

<enforcement>
Clause Code MUST NOT skip or defer verification of these rules. All external data access patterns must be reviewed for compliance with R-SAFE-001 through R-SAFE-006 before merge.
</enforcement>