# Standardize Integration Testing Through External API Call Patterns: Integration Test Fixtures

These rules are ALWAYS ACTIVE for all integration test fixture files organized in framework-specific directories that validate external API invocation patterns.

### Rules

- **R-INTTEST-001** MAY: Integration test fixtures MAY include nested or chained API calls (e.g., `requests.get(requests.get())`) to validate complex interaction patterns.

### Verify

```bash
# Find test fixtures with direct external API invocations
find . -path '*/test/fixtures/*' -name '*.py' | xargs grep -l 'Variable\.get\|app\.get\|app\.post\|requests\.get\|httpx\.'

# Count integration test fixtures across frameworks
grep -r 'testing\.integration=' crates/*/resources/test/fixtures/ | wc -l

# Verify framework-specific directory organization
find crates/*/resources/test/fixtures -type d -mindepth 1 -maxdepth 1 | grep -E '(airflow|fastapi|flake8)'
```

**Accept when:**
- Test fixture files contain direct invocations of framework-specific external APIs (Variable.get, app.get, app.post, requests.get, httpx operations, etc.)
- Test fixtures are organized in framework-specific directories with rule identifiers in filenames following the pattern `resources/test/fixtures/{framework}/{rule_id}.py`
- Integration test patterns are detected with significance scores above 90% across at least 10 fixture files
- Test fixtures include both positive test cases (valid API usage) and negative test cases (invalid usage)
- For FastAPI tests, route handler definitions are combined with dependency injection patterns (Depends, Security)
- For async frameworks, test fixtures properly distinguish between sync and async API invocation patterns using appropriate async/await syntax

<enforcement>
Claude Code MUST NOT skip or defer verification. Test fixtures must be validated against framework-specific organization requirements and external API invocation patterns before acceptance.
</enforcement>