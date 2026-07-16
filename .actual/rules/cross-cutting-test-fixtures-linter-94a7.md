# Standardize Test Function Naming with Async Framework Prefixes: Test Fixtures Linter

These rules are ALWAYS ACTIVE for test fixture files in linter resource directories that validate async framework behavior (trio, anyio) and web framework parameter patterns (fastapi).

### Rules

- **R-FIXTURE-001** SHOULD: Test fixtures for linter rules SHOULD group related test functions by framework in the same file, with naming that reflects the linter rule identifier (e.g., ASYNC115, ASYNC116, FAST002).
- **R-FIXTURE-002** MUST: Test functions in linter fixture directories include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names.
- **R-FIXTURE-003** MUST: Async framework validation tests are declared with 'async def' and include the framework name in the function identifier.
- **R-FIXTURE-004** MUST: Test function names follow snake_case convention with tokens ordered as 'test_{framework}_{scenario}' or 'test_{feature}_{parameter_type}'.

### Verify

```bash
# Count test functions with framework identifiers in fixture directories
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -E '(trio|anyio|fastapi)' | wc -l

# Find async test functions in fixture directories
find crates/ruff_linter/resources/test/fixtures/ -name '*.py' -exec grep -l 'async def test_' {} \;

# Identify test functions missing framework identifiers (potential violations)
grep -r 'def test_' crates/ruff_linter/resources/test/fixtures/ | grep -v -E '(trio|anyio|fastapi|ellipsis|simple)' | head -20
```

**Accept when:**
- Test functions in linter fixture directories include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) in their names
- Async framework validation tests are declared with 'async def' and include the framework name in the function identifier
- Test function names follow snake_case convention with tokens ordered as 'test_{framework}_{scenario}' or 'test_{feature}_{parameter_type}'
- Test files are named after linter rule identifiers (ASYNC115.py, ASYNC116.py, FAST002_2.py) and contain related test functions grouped by framework

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming patterns in linter fixture directories. All new test fixtures MUST conform to the naming convention before acceptance. Violations MUST be identified and corrected during code review.
</enforcement>