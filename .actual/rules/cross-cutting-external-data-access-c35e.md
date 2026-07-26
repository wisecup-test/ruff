# Use .get() Method Pattern for Safe External Data Access in Testing Infrastructure: External Data Access

These rules are ALWAYS ACTIVE for all code accessing external data structures in the mdtest testing infrastructure, including code block access by index, directive lookup by key, file reference access by index, diagnostic filtering operations, and snapshot validation.

### Rules

- **R-EXT-001** SHOULD: External data access patterns SHOULD be consolidated in parser and matcher modules to centralize boundary handling logic.
- **R-EXT-002** MUST: All external data collection access (code_blocks, directives, files) MUST use the .get() method returning Option rather than direct indexing.
- **R-EXT-003** MUST: No unwrap() or expect() calls MUST exist on external data collection access results without explicit exception documentation.
- **R-EXT-004** SHOULD: Use descriptive variable names for Option results (e.g., maybe_block, directive_opt) to signal None-handling requirement.
- **R-EXT-005** SHOULD: Prefer match expressions over if-let when None case requires error reporting to make both paths explicit.
- **R-EXT-006** MAY: Consider wrapping common access patterns (e.g., get_code_block_at_index) in helper methods that standardize error messages.
- **R-EXT-007** MUST: Exception EX-001 applies only when data structure is proven non-empty through prior validation in the same function scope, with rationale documented in code comment.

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
- All external data collection access (code_blocks, directives, files) uses .get() method returning Option
- No unwrap() or expect() calls exist on external data collection access results
- Clippy indexing_slicing warnings are zero for mdtest crate source files
- Any exceptions are documented with rationale in code comments and approved by mdtest crate maintainer
- Test coverage demonstrates the guarantee holds under all execution paths for any exceptions

<enforcement>
Clause Code MUST NOT skip or defer verification of .get() method usage on external data structures. All external data access must be reviewed for Option-returning patterns before merge.
</enforcement>