# Adopt Dependency Injection for Authorization in FastAPI Endpoints: Authorization Parameters Positioned

These rules are ALWAYS ACTIVE for all FastAPI route handlers decorated with @app.get, @app.post, @app.put, @app.delete, or similar HTTP method decorators that access user-specific resources or perform operations requiring authentication.

### Rules

- **R-AUTHZ-001** SHOULD: Authorization parameters SHOULD be positioned before business logic parameters in endpoint function signatures for visibility.

### Verify

```bash
# Check that all protected endpoints use Depends() or Security() for authorization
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
- Authorization parameters appear before business logic parameters in endpoint signatures

<enforcement>
Claude Code MUST NOT skip or defer verification. All protected endpoints MUST include authorization dependencies positioned before business logic parameters. Violations MUST be caught during code review and CI pipeline checks.
</enforcement>