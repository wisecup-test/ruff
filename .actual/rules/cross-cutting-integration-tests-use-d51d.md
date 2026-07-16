# Standardize Integration Testing Patterns for External API Interactions: Integration Tests Use

These rules are ALWAYS ACTIVE for integration test files that validate external API interactions, particularly in FastAPI route handlers, Airflow task definitions, and HTTP client library usage contexts.

### Rules

- **R-INT-001** SHOULD: Integration tests SHOULD use async/await patterns when testing concurrent API interactions to accurately reflect production runtime behavior.

### Verify

```bash
# Verify response_model validation patterns in FastAPI fixtures
grep -r 'response_model=' crates/ruff_linter/resources/test/fixtures/fastapi/ | grep -E '(app\.(get|post|put|delete))' | wc -l

# Verify Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
grep -r '@task' crates/ruff_linter/resources/test/fixtures/airflow/ | grep -A 5 'Variable.get' | wc -l

# Verify async route handlers are present in test fixtures
grep -r 'async def' crates/ruff_linter/resources/test/fixtures/ | grep -E '(app\.(get|post))' | wc -l
```

**Accept when:**
- Verify commands return non-zero counts indicating presence of response_model validation patterns in FastAPI fixtures
- Airflow test fixtures demonstrate Variable.get usage within @task decorated functions
- Async route handlers are present in test fixtures, validating concurrent API interaction patterns
- Integration tests use framework-native validation (response_model, BaseModel) for contract verification
- HTTP client calls in test files are properly mocked using decorators or isolation tools
- pytest-asyncio is configured for async test execution

<enforcement>
Clause Code MUST NOT skip or defer verification. CI pipeline checks for pytest-asyncio configuration in test files containing async API handlers. Code review must verify integration tests use framework-native validation. Static analysis tools detect HTTP client calls without proper mocking. Violations block merge; exceptions require tech lead approval with documented justification and expiration date.
</enforcement>