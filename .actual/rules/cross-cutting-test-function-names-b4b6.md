# Standardize Test Framework Function Naming with test_ Prefix: Test Function Names

These rules are ALWAYS ACTIVE for all test functions in dedicated test directories and test fixture files intended for automated test discovery and execution.

### Rules

- **R-TEST-001** MUST: Test function names MUST be descriptive and indicate the specific behavior or scenario being tested.
- **R-TEST-002** MUST: All test functions intended for automated discovery MUST use the `test_` prefix in their function name.
- **R-TEST-003** MUST: Asynchronous test functions MUST use `async def test_*` to maintain naming consistency while supporting asynchronous execution models.
- **R-TEST-004** SHOULD: Helper functions within test modules SHOULD use underscore prefix (`_helper_function`) or clear non-test naming patterns to prevent accidental discovery.
- **R-TEST-005** SHOULD: Test files SHOULD be placed in dedicated test directories (resources/test/fixtures/, tests/) to separate test code from application code.
- **R-TEST-006** MAY: Framework-specific fixture functions decorated with `@pytest.fixture` or similar decorators MAY be exempted from the `test_` prefix requirement when they provide test dependencies rather than execute tests (EX-001).
- **R-TEST-007** MAY: Helper functions within test modules that are called by test functions but do not themselves constitute independent test cases MAY be exempted from the `test_` prefix requirement (EX-002).

### Verify

```bash
# Count synchronous test functions
grep -r 'def test_' tests/ resources/test/fixtures/ | wc -l

# Count asynchronous test functions
grep -r 'async def test_' tests/ resources/test/fixtures/ | wc -l

# Find test files without any test functions (excluding __init__.py)
find tests/ resources/test/fixtures/ -name '*.py' -exec grep -L 'def test_\|async def test_' {} \; | grep -v __init__.py
```

**Accept when:**
- All test functions intended for automated discovery use the `test_` prefix in their function name
- Test discovery tools successfully identify and execute all test cases without manual configuration
- Helper functions within test modules use non-test naming patterns (underscore prefix or clear helper names) to avoid accidental discovery
- Asynchronous test functions use `async def test_*` naming convention
- Framework-specific fixture functions and helper functions are documented with clear rationale for exemptions

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming conventions. All test functions in scope MUST be verified to comply with the `test_` prefix requirement unless explicitly exempted and documented.
</enforcement>