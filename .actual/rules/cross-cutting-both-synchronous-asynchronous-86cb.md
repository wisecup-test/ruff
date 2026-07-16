# Standardize Test Framework Function Naming with test_ Prefix: Both Synchronous Asynchronous

These rules are ALWAYS ACTIVE for all test functions in dedicated test directories and test fixture files intended for automated test discovery and execution across multiple testing frameworks.

### Rules

- **R-TEST-001** MUST: Both synchronous and asynchronous test functions MUST follow the same test_ naming convention (def test_* or async def test_*).
- **R-TEST-002** MUST: All test functions intended for automated discovery in test directories MUST use the test_ prefix in their function name.
- **R-TEST-003** MUST: Helper functions within test modules MUST use non-test naming patterns (underscore prefix or clear helper names) to avoid accidental discovery as test cases.
- **R-TEST-004** SHOULD: Test files SHOULD be located in dedicated test directories (resources/test/fixtures/, tests/) to separate test code from application code.
- **R-TEST-005** MAY: Framework-specific fixture functions decorated with @pytest.fixture or similar decorators MAY be exempted from the test_ prefix requirement when they provide test dependencies rather than execute tests.
- **R-TEST-006** MAY: Helper functions within test modules that are called by test functions but do not themselves constitute independent test cases MAY be exempted from the test_ prefix requirement.

### Verify

```bash
# Count synchronous test functions
grep -r 'def test_' tests/ resources/test/fixtures/ | wc -l

# Count asynchronous test functions
grep -r 'async def test_' tests/ resources/test/fixtures/ | wc -l

# Find test files that may lack test_ prefixed functions (excluding __init__.py)
find tests/ resources/test/fixtures/ -name '*.py' -exec grep -L 'def test_\|async def test_' {} \; | grep -v __init__.py
```

**Accept when:**
- All test functions intended for automated discovery use the test_ prefix in their function name
- Test discovery tools successfully identify and execute all test cases without manual configuration
- Helper functions within test modules use non-test naming patterns (underscore prefix or clear helper names) to avoid accidental discovery
- Both synchronous (def test_*) and asynchronous (async def test_*) test functions follow the same naming convention
- Framework-specific fixture functions and helper functions are documented with clear rationale for exemptions

<enforcement>
Claude Code MUST NOT skip or defer verification of test function naming conventions. All test functions in scope MUST be verified to follow the test_ prefix pattern or be explicitly documented as exceptions with approval rationale.
</enforcement>