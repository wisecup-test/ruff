# Standardize Integration Testing Patterns for External API Interactions: Integration Tests Not

These rules are ALWAYS ACTIVE for integration tests exercising external API interactions, particularly in FastAPI route handlers, Airflow task definitions, and HTTP client library usage across the codebase.

### Rules

- **R-INT-001** MUST NOT: Integration tests MUST NOT bypass framework validation layers when testing API contracts, as this creates false confidence in contract adherence.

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

<enforcement>
Claude Code MUST NOT skip or defer verification. Integration tests must use framework-native validation (response_model, BaseModel) and properly mock HTTP clients. CI pipeline checks for pytest-asyncio configuration in test files containing async API handlers. Code review blocks merge if integration tests lack response_model validation or make real network calls (detected by pytest-socket).
</enforcement>