# Adopt Dependency Injection for Authorization in FastAPI Endpoints: Oauth2 Token Based

These rules are ALWAYS ACTIVE for all FastAPI route handlers decorated with @app.get, @app.post, @app.put, @app.delete, or similar HTTP method decorators that access user-specific resources or perform operations requiring authentication.

### Rules

- **R-OAUTH2-001** SHOULD: OAuth2 or token-based authorization SHOULD use Security() rather than Depends() to signal security-specific dependencies.

### Verify

```bash
# Check that all protected endpoints use authorization dependencies
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends\|Security" | grep -v "test_" | grep -v "#" || echo "All endpoints use authorization dependencies"

# Run authorization-focused tests
python -m pytest tests/ -k "auth" -v

# Run ruff linter with FastAPI authorization checks
ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/
```

**Accept when:**
- All protected FastAPI endpoints include at least one Depends() or Security() parameter for authorization
- Authorization dependency functions are defined in a centralized location and have corresponding unit tests
- Linting passes with no violations of authorization dependency requirements (e.g., FAST002 rule)
- Public endpoints that require no authentication are explicitly documented with justification

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis using ruff linter with FAST002 rule enabled is mandatory. Code review checklist verification of authorization dependencies on all new or modified endpoints is required. CI pipeline MUST fail if ruff detects endpoints missing authorization dependencies unless an explicit exception is documented and approved by the security team.
</enforcement>