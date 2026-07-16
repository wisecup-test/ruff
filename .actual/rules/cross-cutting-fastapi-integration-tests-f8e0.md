# Standardize Integration Testing Through External API Call Patterns: Fastapi Integration Tests

These rules are ALWAYS ACTIVE for all FastAPI integration test fixtures organized in framework-specific directories and validating dependency injection patterns through external API invocations.

### Rules

- **R-FAST-INT-001** SHOULD: FastAPI integration tests SHOULD validate dependency injection patterns using Depends() and Security() decorators alongside route handler definitions.

### Verify

```bash
# Find test fixtures with direct external API invocations
find . -path '*/test/fixtures/*' -name '*.py' | xargs grep -l 'Variable\.get\|app\.get\|app\.post\|requests\.get\|httpx\.'

# Count integration test fixtures with testing.integration marker
grep -r 'testing\.integration=' crates/*/resources/test/fixtures/ | wc -l

# Verify framework-specific directory organization
find crates/*/resources/test/fixtures -type d -mindepth 1 -maxdepth 1 | grep -E '(airflow|fastapi|flake8)'
```

**Accept when:**
- Test fixture files contain direct invocations of framework-specific external APIs (Variable.get, app.get, app.post, requests.get, httpx operations)
- Test fixtures are organized in framework-specific directories with rule identifiers in filenames
- Integration test patterns are detected with significance scores above 90% across at least 10 fixture files
- FastAPI test fixtures combine route handler definitions with dependency injection patterns (Depends, Security)
- Test fixtures include both positive test cases (valid API usage) and negative test cases (invalid usage)

<enforcement>
Claude Code MUST NOT skip or defer verification. Test fixtures must be validated against framework-specific organization structure and external API invocation patterns before acceptance.
</enforcement>