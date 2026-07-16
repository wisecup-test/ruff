# Enforce Dependency Injection for Authorization in FastAPI Public Endpoints: Authorization Dependencies Positioned

These rules are ALWAYS ACTIVE for all FastAPI route handlers decorated with @app.get, @app.post, @app.put, @app.delete, @app.patch, or other HTTP method decorators that expose public API endpoints requiring user authentication or authorization.

### Rules

- **R-FAST-001** MUST: All public API endpoints MUST declare authorization dependencies using Depends() or Security() in their function parameter lists.
- **R-FAST-002** SHOULD: Authorization dependencies SHOULD be positioned consistently in parameter lists (either first or last) across all endpoints for readability and maintainability.
- **R-FAST-003** MUST: Authorization dependency functions MUST be defined in a centralized auth module and reused across endpoints rather than implemented inline.
- **R-FAST-004** SHOULD: Authorization parameters SHOULD be required (non-default) to prevent accidental bypass through optional parameters.
- **R-FAST-005** MUST: Endpoints explicitly designed for anonymous public access MUST document this exception in their docstring and maintain an exception registry.

### Verify

```bash
# Check for endpoints without authorization dependencies
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | grep -v 'Depends\|Security' | grep -v 'test' || echo 'All endpoints have dependencies'

# Run ruff linter with FAST002 rule
ruff check --select FAST002 .

# Run authorization-specific tests
pytest tests/ -k 'test_authorization' -v
```

**Accept when:**
- All public API endpoints declare authorization dependencies using Depends() or Security()
- Linter checks (FAST002) pass with no violations for missing authorization dependencies
- Authorization dependency functions are defined in a centralized auth module and reused across endpoints
- Authorization parameters are positioned consistently across all endpoints
- Exceptions are documented in endpoint docstrings and registered in the exception registry
- All authorization-specific tests pass

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API endpoints MUST be checked for proper authorization dependency injection before code is approved.
</enforcement>