# Standardize Test Function Naming with Async Framework Prefixes: Test Function Names

These rules are ALWAYS ACTIVE for test fixtures in linter resource directories validating async framework behavior (trio, anyio) and web framework parameter patterns (fastapi).

### Rules

- **R-TEST-001** SHOULD: Test function names SHOULD use snake_case with descriptive tokens that identify both the framework context and the specific behavior being validated.
- **R-TEST-002** SHOULD: Test function names SHOULD include framework identifiers (trio, anyio, fastapi) or descriptive scenario tokens (ellipsis, simple) as the first token after 'test_'.
- **R-TEST-003** SHOULD: Async framework validation tests SHOULD be declared with 'async def' and include the framework name in the function identifier.
- **R-TEST-004** SHOULD: Test function names SHOULD follow the pattern 'test_{framework}_{scenario}' or 'test_{feature}_{parameter_type}' for consistency across test groups.

### Verify

```bash
# Count test functions with framework identifiers in linter fixtures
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
- Test files are organized by linter rule identifier (e.g., ASYNC115.py, ASYNC116.py, FAST002_2.py) with consistent naming patterns within each file

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming patterns in linter fixture directories. Violations MUST be flagged during code review and CI pipeline checks.
</enforcement>