# Standardize Integration Testing Through External API Call Patterns: Test Fixtures Validating

These rules are ALWAYS ACTIVE for all test fixture files in framework-specific directories that validate integration testing patterns through external API call invocations.

### Rules

- **R-FIXTURE-001** MUST: Test fixtures validating framework-specific rules MUST be organized by framework name and rule identifier in the path structure (e.g., fixtures/airflow/AIR003.py, fixtures/fastapi/FAST001.py).
- **R-FIXTURE-002** MUST: Test fixtures MUST contain direct invocations of framework-specific external APIs (Variable.get, app.get, app.post, requests.get, httpx operations, etc.).
- **R-FIXTURE-003** SHOULD: Test fixtures SHOULD include both positive test cases (valid API usage) and negative test cases (invalid usage) to validate detection capabilities.
- **R-FIXTURE-004** SHOULD: For FastAPI tests, fixtures SHOULD combine route handler definitions with dependency injection patterns (Depends, Security) to validate complete integration scenarios.
- **R-FIXTURE-005** SHOULD: For async frameworks, test fixtures SHOULD properly distinguish between sync and async API invocation patterns using appropriate async/await syntax.
- **R-FIXTURE-006** MAY: Test fixtures MAY include documentation of the specific framework version and API contracts they validate to support future maintenance.

### Verify

```bash
# Find test fixtures with direct external API invocations
find . -path '*/test/fixtures/*' -name '*.py' | xargs grep -l 'Variable\.get\|app\.get\|app\.post\|requests\.get\|httpx\.' || echo "No fixtures found"

# Verify framework-specific directory organization
find . -path '*/test/fixtures/*' -type d -mindepth 1 -maxdepth 1 | grep -E '(airflow|fastapi|flake8|async)' || echo "No framework directories found"

# Check for integration test markers
grep -r 'testing\.integration=' . --include='*.py' 2>/dev/null | wc -l || echo "0"
```

**Accept when:**
- Test fixture files contain direct invocations of framework-specific external APIs (Variable.get, app.get, requests.get, httpx operations, etc.)
- Test fixtures are organized in framework-specific directories with rule identifiers in filenames
- Integration test patterns are detected with significance scores above 90% across at least 10 fixture files
- Both positive and negative test cases are present for comprehensive validation coverage
- Async fixtures properly use async/await syntax where applicable

<enforcement>
Claude Code MUST NOT skip or defer verification of test fixture organization and external API invocation patterns. All new test fixtures MUST follow framework-specific directory structure and include direct API calls. Violations MUST be flagged for review.
</enforcement>