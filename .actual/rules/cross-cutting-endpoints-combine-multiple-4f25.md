# Enforce Dependency Injection for Authorization in FastAPI Public Endpoints: Endpoints Combine Multiple

These rules are ALWAYS ACTIVE for all FastAPI route handlers decorated with @app.get, @app.post, @app.put, @app.delete, @app.patch, or other HTTP method decorators that expose public API endpoints requiring user authentication or authorization.

### Rules

- **R-FAST-001** MAY: Endpoints MAY combine multiple authorization dependencies (e.g., Depends() and Security()) when multiple authorization contexts are required.

### Verify

```bash
# Check for endpoints without authorization dependencies
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | grep -v 'Depends\|Security' | grep -v 'test' || echo 'All endpoints have dependencies'

# Run ruff linter checks for FastAPI authorization patterns
ruff check --select FAST002 .

# Run authorization-specific tests
pytest tests/ -k 'test_authorization' -v
```

**Accept when:**
- All public API endpoints declare authorization dependencies using Depends() or Security()
- Linter checks (FAST002) pass with no violations for missing authorization dependencies
- Authorization dependency functions are defined in a centralized auth module and reused across endpoints
- Endpoints combining multiple authorization dependencies have clear documentation of authorization requirements
- Authorization parameters are positioned consistently (recommend as first parameters) across all endpoints

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API endpoints MUST declare authorization dependencies unless explicitly exempted (EXC-001: anonymous public access, EXC-002: legacy endpoints during migration). Violations MUST be caught by automated linter checks in CI pipeline and blocked from merge.
</enforcement>