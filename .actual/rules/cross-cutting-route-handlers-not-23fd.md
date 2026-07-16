# Enforce Dependency Injection for Authorization in FastAPI Public Endpoints: Route Handlers Not

These rules are ALWAYS ACTIVE for all FastAPI route handlers in public API endpoints that require user authentication or authorization.

### Rules

- **R-FAST-001** MUST_NOT: Route handlers MUST NOT perform inline authorization checks that bypass the dependency injection system.

### Verify

```bash
# Check for endpoints without Depends or Security declarations
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | grep -v 'Depends\|Security' | grep -v 'test' || echo 'All endpoints have dependencies'

# Run ruff linter to detect missing authorization dependencies
ruff check --select FAST002 .

# Run authorization-specific tests
pytest tests/ -k 'test_authorization' -v
```

**Accept when:**
- All public API endpoints declare authorization dependencies using Depends() or Security()
- Linter checks (FAST002) pass with no violations for missing authorization dependencies
- Authorization dependency functions are defined in a centralized auth module and reused across endpoints
- No inline authorization checks are found in route handler function bodies

<enforcement>
Claude Code MUST NOT skip or defer verification. All public FastAPI endpoints must be audited for compliance with dependency injection patterns before code review approval.
</enforcement>