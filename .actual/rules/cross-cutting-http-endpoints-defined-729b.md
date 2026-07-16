# Adopt FastAPI with Dependency Injection for HTTP Endpoint Authorization: Http Endpoints Defined

These rules are ALWAYS ACTIVE for all HTTP endpoint definitions in FastAPI applications using decorator-based routing.

### Rules

- **R-FASTAPI-001** MUST: All HTTP endpoints MUST be defined using FastAPI decorator-based routing (@app.get, @app.post, @app.put, @app.delete, @app.patch).
- **R-FASTAPI-002** MUST: All HTTP endpoints MUST include at least one security-related dependency using Depends() or Security() for authentication and authorization.
- **R-FASTAPI-003** MUST: Authentication and authorization logic MUST be centralized in reusable dependency functions (e.g., get_current_user, get_oauth2_user) rather than implemented inline within endpoint bodies.
- **R-FASTAPI-004** SHOULD: Security dependencies should appear in a consistent position within endpoint function signatures (recommend last parameter) for readability and maintainability.
- **R-FASTAPI-005** SHOULD: Endpoint templates and code snippets should include security dependencies by default to reduce the risk of omission.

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
Claude Code MUST NOT skip or defer verification. All HTTP endpoints must be verified to include security dependencies before code is accepted.
</enforcement>