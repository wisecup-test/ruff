# Standardize Integration Testing Patterns for External API Interactions: Integration Tests Use

These rules are ALWAYS ACTIVE for integration test files that validate external API interactions, particularly in FastAPI route handlers, Airflow task definitions, and HTTP client usage patterns.

### Rules

- **R-INT-001** MAY: Integration tests MAY use Query parameter defaults and validation constraints to verify input validation behavior at API boundaries.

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
Clause Code MUST NOT skip or defer verification. CI pipeline checks for pytest-asyncio configuration in test files containing async API handlers. Code review checklist verifies integration tests use framework-native validation (response_model, BaseModel). Static analysis tools (ruff) detect HTTP client calls in test files without proper mocking decorators. CI fails if integration tests make real network calls (detected by pytest-socket).
</enforcement>