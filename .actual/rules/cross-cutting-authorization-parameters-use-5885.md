# Enforce Dependency Injection for Authorization in FastAPI Public Endpoints: Authorization Parameters Use

These rules are ALWAYS ACTIVE for all FastAPI route handlers in public API endpoints that require user authentication or authorization.

### Rules

- **R-FAST-001** SHOULD: Authorization parameters SHOULD use type annotations (e.g., `current_user: User`) to document the expected authorization context.
- **R-FAST-002** MUST: All public API endpoints decorated with `@app.get`, `@app.post`, `@app.put`, `@app.delete`, or `@app.patch` MUST declare authorization dependencies using `Depends()` or `Security()` unless explicitly exempted.
- **R-FAST-003** SHOULD: Authorization parameters SHOULD be positioned consistently (recommend as first parameters) across all endpoints for readability.
- **R-FAST-004** SHOULD: Authorization dependency functions SHOULD be defined in a centralized auth module and reused across endpoints.
- **R-FAST-005** MUST: Authorization dependency declarations MUST NOT be omitted from endpoints requiring user authentication or authorization.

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
- All public API endpoints declare authorization dependencies using `Depends()` or `Security()`
- Linter checks (FAST002) pass with no violations for missing authorization dependencies
- Authorization dependency functions are defined in a centralized auth module and reused across endpoints
- Authorization parameters include type annotations documenting the expected authorization context
- No endpoints are found without authorization dependencies (excluding test files and explicitly exempted endpoints)

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API endpoints MUST be checked for proper authorization dependency injection before accepting changes.
</enforcement>