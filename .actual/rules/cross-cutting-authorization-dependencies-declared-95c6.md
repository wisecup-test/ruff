# Enforce Dependency Injection for Authorization in FastAPI Public Endpoints: Authorization Dependencies Declared

These rules are ALWAYS ACTIVE for all FastAPI route handlers in public API endpoints that require user authentication or authorization.

### Rules

- **R-FAST-001** MUST: Authorization dependencies MUST be declared as typed function parameters in route handler signatures using Depends() or Security().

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
- All public API endpoints declare authorization dependencies using Depends() or Security()
- Linter checks (FAST002) pass with no violations for missing authorization dependencies
- Authorization dependency functions are defined in a centralized auth module and reused across endpoints
- No endpoints bypass authorization through inline checks or middleware-only patterns

<enforcement>
Claude Code MUST NOT skip or defer verification. All public FastAPI endpoints must declare authorization dependencies explicitly in their function signatures.
</enforcement>