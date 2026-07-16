# Adopt FastAPI with Dependency Injection for HTTP Endpoint Authorization: Security Dependencies Positioned

These rules are ALWAYS ACTIVE for all FastAPI HTTP endpoint definitions using decorator-based routing (@app.get, @app.post, @app.put, @app.delete, @app.patch) and authentication/authorization logic.

### Rules

- **R-FASTAPI-SEC-001** MUST: All HTTP endpoints defined with FastAPI decorators include at least one security-related dependency (Depends or Security) in their parameter list.
- **R-FASTAPI-SEC-002** SHOULD: Security dependencies SHOULD be positioned consistently in endpoint parameter lists (either first or last) to maintain readability.
- **R-FASTAPI-SEC-003** MUST: Authentication and authorization logic MUST be centralized in reusable dependency functions, not duplicated across endpoint bodies.
- **R-FASTAPI-SEC-004** SHOULD: Dependency functions (get_current_user, get_oauth2_user) SHOULD be maintained in a dedicated auth module to ensure consistency across endpoints.

### Verify

```bash
# Check for endpoints without dependency injection
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | grep -v 'Depends\|Security' && echo 'Found endpoints without dependency injection' || echo 'All endpoints use dependency injection'

# Run authentication tests
python -m pytest tests/ -k 'test_auth' -v

# Check for inline auth checks instead of dependency injection
grep -r 'def get_.*(' --include='*.py' | grep -E '(current_user|oauth2_user)' | grep -v 'Depends\|Security' && echo 'Found inline auth checks' || echo 'No inline auth checks detected'
```

**Accept when:**
- All HTTP endpoints defined with FastAPI decorators include at least one security-related dependency (Depends or Security)
- Authentication and authorization logic is centralized in dependency functions, not duplicated across endpoint bodies
- Unit tests successfully override security dependencies to test endpoints without requiring full authentication infrastructure
- No endpoints are found without dependency injection (except explicitly documented public endpoints with security team approval)

<enforcement>
Claude Code MUST NOT skip or defer verification. All new FastAPI endpoints MUST include security dependencies before merge. Violations block pull requests until remediated.
</enforcement>