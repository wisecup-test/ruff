# Standardize Integration Testing Through External API Call Patterns: Test Fixtures Http

These rules are ALWAYS ACTIVE for all test fixture files in framework-specific directories that validate integration testing patterns through external API call invocations.

### Rules

- **R-FIXTURE-HTTP-001** MUST: Test fixtures for HTTP client libraries MUST distinguish between synchronous (requests, urllib) and asynchronous (httpx, aiohttp) invocation patterns.

### Verify

```bash
# Find test fixture files with direct external API invocations
find . -path '*/test/fixtures/*' -name '*.py' | xargs grep -l 'Variable\.get\|app\.get\|app\.post\|requests\.get\|httpx\.'

# Count integration test fixtures
grep -r 'testing\.integration=' crates/*/resources/test/fixtures/ | wc -l

# Verify framework-specific directory organization
find crates/*/resources/test/fixtures -type d -mindepth 1 -maxdepth 1 | grep -E '(airflow|fastapi|flake8)'
```

**Accept when:**
- Test fixture files contain direct invocations of framework-specific external APIs (Variable.get, app.get, requests.get, httpx operations, etc.)
- Test fixtures are organized in framework-specific directories with rule identifiers in filenames following the pattern `resources/test/fixtures/{framework}/{rule_id}.py`
- Integration test patterns are detected with significance scores above 90% across at least 10 fixture files
- Both positive test cases (valid API usage) and negative test cases (invalid usage) are present to validate detection capabilities
- For async frameworks, test fixtures properly distinguish between sync and async API invocation patterns using appropriate async/await syntax

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. Test fixtures must be validated against framework-specific organization structure and external API invocation patterns before acceptance.
</enforcement>