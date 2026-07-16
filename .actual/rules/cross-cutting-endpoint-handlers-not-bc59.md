# Adopt Dependency Injection for Authorization in FastAPI Endpoints: Endpoint Handlers Not

These rules are ALWAYS ACTIVE for all FastAPI route handlers decorated with @app.get, @app.post, @app.put, @app.delete, or similar HTTP method decorators that access user-specific resources or perform operations requiring authentication.

### Rules

- **R-DIAUTH-001** MUST NOT: Endpoint handlers MUST NOT implement authorization logic directly within the function body; authorization MUST be delegated to dependency functions using FastAPI's Depends() or Security() mechanisms.

### Verify

```bash
# Check that all protected endpoints use Depends or Security for authorization
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends\|Security" | grep -v "test_" | grep -v "#" || echo "All endpoints use authorization dependencies"

# Run authorization-related tests
python -m pytest tests/ -k "auth" -v

# Run ruff linter with FAST002 rule to detect missing authorization dependencies
ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/
```

**Accept when:**
- All protected FastAPI endpoints include at least one Depends() or Security() parameter for authorization
- Authorization dependency functions are defined in a centralized location (e.g., dependencies.py or auth.py) and have corresponding unit tests
- Linting passes with no violations of authorization dependency requirements (e.g., FAST002 rule)
- Public health check or status endpoints are explicitly documented as exceptions with justification

<enforcement>
Claude Code MUST NOT skip or defer verification. All protected endpoints MUST use dependency injection for authorization. Violations block CI pipeline and require security team approval for exceptions.
</enforcement>