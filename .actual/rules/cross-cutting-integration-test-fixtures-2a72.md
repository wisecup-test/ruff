# Standardize Integration Testing Through External API Call Patterns: Integration Test Fixtures

These rules are ALWAYS ACTIVE for all integration test fixture files organized in framework-specific directories that validate external API invocations across Airflow, FastAPI, and HTTP client frameworks.

### Rules

- **R-INTTEST-001** MUST: Integration test fixtures MUST invoke external API boundaries directly using framework-native methods (e.g., Variable.get() for Airflow, app.get()/app.post() for FastAPI, requests.get()/httpx.post() for HTTP clients).
- **R-INTTEST-002** MUST: Test fixtures MUST be organized in framework-specific directories following the pattern: resources/test/fixtures/{framework}/{rule_id}.py
- **R-INTTEST-003** SHOULD: Include both positive test cases (valid API usage) and negative test cases (invalid usage) to validate detection capabilities.
- **R-INTTEST-004** SHOULD: For FastAPI tests, combine route handler definitions with dependency injection patterns (Depends, Security) to validate complete integration scenarios.
- **R-INTTEST-005** SHOULD: For async frameworks, ensure test fixtures properly distinguish between sync and async API invocation patterns using appropriate async/await syntax.
- **R-INTTEST-006** SHOULD: Document the specific framework version and API contracts that each test fixture validates to support future maintenance.

### Verify

```bash
# Find test fixtures with direct external API invocations
find . -path '*/test/fixtures/*' -name '*.py' | xargs grep -l 'Variable\.get\|app\.get\|app\.post\|requests\.get\|httpx\.'

# Count integration test fixtures by framework
grep -r 'testing\.integration=' crates/*/resources/test/fixtures/ | wc -l

# Verify framework-specific directory structure
find crates/*/resources/test/fixtures -type d -mindepth 1 -maxdepth 1 | grep -E '(airflow|fastapi|flake8)'
```

**Accept when:**
- Test fixture files contain direct invocations of framework-specific external APIs (Variable.get, app.get, requests.get, httpx operations, etc.)
- Test fixtures are organized in framework-specific directories with rule identifiers in filenames
- Integration test patterns are detected with significance scores above 90% across at least 10 fixture files
- Both positive and negative test cases are present for validation coverage
- Async fixtures use appropriate async/await syntax for async framework patterns
- Framework version and API contract documentation is present in fixture files

<enforcement>
Claude Code MUST NOT skip or defer verification. Test fixtures must demonstrate direct external API invocation patterns and proper framework-specific organization. Violations flagged by the pattern detection pipeline (significance < 90%) or CI organization checks require review and justification.
</enforcement>