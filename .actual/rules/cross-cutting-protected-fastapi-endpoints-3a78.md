# Adopt Dependency Injection for Authorization in FastAPI Endpoints: Protected Fastapi Endpoints

These rules are ALWAYS ACTIVE for all FastAPI route handlers that access user-specific resources or perform operations requiring authentication, role-based access control, or permission checks.

### Rules

- **R-FASTAPI-AUTH-001** MUST: Protected FastAPI endpoints MUST declare authorization dependencies using Depends() or Security() in their function signatures.

### Verify

```bash
# Check for endpoints missing authorization dependencies
grep -r "@app\.(get|post|put|delete|patch)" --include="*.py" | grep -v "Depends\|Security" | grep -v "test_" | grep -v "#" || echo "All endpoints use authorization dependencies"

# Run authorization-related tests
python -m pytest tests/ -k "auth" -v

# Run ruff linter with FAST002 rule to detect missing authorization dependencies
ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/
```

**Accept when:**
- All protected FastAPI endpoints include at least one Depends() or Security() parameter for authorization
- Authorization dependency functions are defined in a centralized location and have corresponding unit tests
- Linting passes with no violations of authorization dependency requirements (e.g., FAST002 rule)
- Public health check or status endpoints are explicitly documented as exceptions (EXC-001)

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis using ruff linter with FAST002 rule enabled is mandatory. Code review checklist must verify authorization dependencies on all new or modified endpoints. CI pipeline MUST fail if ruff detects endpoints missing authorization dependencies. Exceptions require security team approval and documentation.
</enforcement>