# Standardize Test Function Naming with Async Framework Prefixes: Test Functions Validating

These rules are ALWAYS ACTIVE for test functions in linter resource directories (e.g., `resources/test/fixtures/`) that validate async framework behavior (trio, anyio) and web framework parameter patterns (fastapi).

### Rules

- **R-TEST-ASYNC-001** MUST: Test functions validating async framework behavior MUST include the framework name (trio, anyio) in the function name using the pattern `test_{framework}_{scenario}`.
- **R-TEST-ASYNC-002** MUST: Async framework validation tests MUST be declared with `async def` to match the async execution model being validated.
- **R-TEST-ASYNC-003** SHOULD: Use snake_case tokens that describe the validation scenario (e.g., `async115_helpers`, `ellipsis_query`) after the framework identifier, prioritizing clarity over brevity.
- **R-TEST-ASYNC-004** SHOULD: When a test file validates multiple scenarios for a single linter rule, group related test functions together and ensure naming consistency across the group (e.g., all ellipsis-related tests use `test_ellipsis_{type}` pattern).

### Verify

```bash
# Count test functions with framework identifiers in fixture directories
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -E '(trio|anyio|fastapi)' | wc -l

# Find async test functions in fixture directories
find crates/ruff_linter/resources/test/fixtures/ -name '*.py' -exec grep -l 'async def test_' {} \;

# Identify test functions missing framework identifiers
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -v -E '(trio|anyio|fastapi|ellipsis|simple)' | head -20
```

**Accept when:**
- Test functions in linter fixture directories include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names.
- Async framework validation tests are declared with `async def` and include the framework name in the function identifier.
- Test function names follow snake_case convention with tokens ordered as `test_{framework}_{scenario}` or `test_{feature}_{parameter_type}`.
- Test files named after linter rule identifiers (ASYNC115.py, ASYNC116.py, FAST002_2.py) contain conformant test function names.

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming patterns in linter fixture directories. Pull requests with non-conformant test function names MUST receive feedback identifying the violation and suggesting corrected names. Existing violations MUST be tracked for gradual remediation.
</enforcement>