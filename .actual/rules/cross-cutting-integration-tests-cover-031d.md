# Standardize Integration Testing Through External API Call Patterns: Integration Tests Cover

These rules are ALWAYS ACTIVE for all test fixture files in framework-specific directories that validate integration patterns through external API invocations.

### Rules

- **R-INT-001** SHOULD: Integration tests SHOULD cover both valid and invalid usage patterns of external API calls to validate linter or analysis tool detection capabilities.

### Verify

```bash
# Find test fixtures with direct external API invocations
find . -path '*/test/fixtures/*' -name '*.py' | xargs grep -l 'Variable\.get\|app\.get\|app\.post\|requests\.get\|httpx\.'

# Count integration test fixtures with testing.integration annotation
grep -r 'testing\.integration=' crates/*/resources/test/fixtures/ | wc -l

# Verify framework-specific directory organization
find crates/*/resources/test/fixtures -type d -mindepth 1 -maxdepth 1 | grep -E '(airflow|fastapi|flake8)'
```

**Accept when:**
- Test fixture files contain direct invocations of framework-specific external APIs (Variable.get, app.get, app.post, requests.get, httpx operations, etc.)
- Test fixtures are organized in framework-specific directories with rule identifiers in filenames following the pattern `resources/test/fixtures/{framework}/{rule_id}.py`
- Integration test patterns are detected with significance scores above 90% across at least 10 fixture files
- Both positive test cases (valid API usage) and negative test cases (invalid usage) are present to validate detection capabilities
- For FastAPI tests, route handler definitions are combined with dependency injection patterns (Depends, Security)
- For async frameworks, test fixtures properly distinguish between sync and async API invocation patterns using appropriate async/await syntax

<enforcement>
Claude Code MUST NOT skip or defer verification. Test fixtures must be organized by framework and include direct external API invocations. CI validation must ensure fixtures follow framework-specific organization structure. Code review must verify new test fixtures include appropriate external API invocations.
</enforcement>