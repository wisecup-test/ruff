# Adopt Dependency Injection for Authorization in FastAPI Endpoints: Endpoints Requiring User

These rules are ALWAYS ACTIVE for all FastAPI route handlers that require user authentication or authorization checks.

### Rules

- **R-FASTAPI-AUTH-001** MUST: Endpoints requiring user identity MUST use type-annotated authorization parameters (e.g., `current_user: User = Depends(get_current_user)`) to enforce type safety and ensure authorization checks cannot be bypassed.

### Verify

```bash
# Check for endpoints missing authorization dependencies
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends\|Security" | grep -v "test_" | grep -v "#" || echo "All endpoints use authorization dependencies"

# Run authorization-focused tests
python -m pytest tests/ -k "auth" -v

# Run ruff linter with FastAPI authorization checks
ruff check --select FAST002 .
```

**Accept when:**
- All protected FastAPI endpoints include at least one `Depends()` or `Security()` parameter for authorization
- Authorization dependency functions are defined in a centralized location (e.g., `dependencies.py` or `auth.py`) and have corresponding unit tests
- Linting passes with no violations of authorization dependency requirements (e.g., FAST002 rule)
- Public endpoints that require no authentication are explicitly documented with justification in docstrings or comments

<enforcement>
Claude Code MUST NOT skip or defer verification. All protected endpoints MUST include type-annotated authorization parameters. Violations block merge until resolved or explicitly approved as exceptions by the security team.
</enforcement>