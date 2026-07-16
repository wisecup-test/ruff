# Enforce Dependency Injection for Authorization in FastAPI Public Endpoints: Public Endpoints Declare

These rules are ALWAYS ACTIVE for all FastAPI route handlers and public API endpoints that require user authentication or authorization.

### Rules

- **R-FAST-001** MUST: Public API endpoints MUST declare authorization dependencies using FastAPI's `Depends()` or `Security()` dependency injection mechanisms.

### Verify

```bash
# Check for endpoints without authorization dependencies
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | grep -v 'Depends\|Security' | grep -v 'test' || echo 'All endpoints have dependencies'

# Run ruff linter with FAST002 rule
ruff check --select FAST002 .

# Run authorization-related tests
pytest tests/ -k 'test_authorization' -v
```

**Accept when:**
- All public API endpoints declare authorization dependencies using `Depends()` or `Security()`
- Linter checks (FAST002) pass with no violations for missing authorization dependencies
- Authorization dependency functions are defined in a centralized auth module and reused across endpoints
- Authorization dependencies are positioned consistently (recommend as first parameters) across all endpoints
- Endpoint docstrings document authorization requirements aligned with dependency declarations

<enforcement>
Claude Code MUST NOT skip or defer verification. All public endpoints must be audited for authorization dependency declarations before accepting changes.
</enforcement>