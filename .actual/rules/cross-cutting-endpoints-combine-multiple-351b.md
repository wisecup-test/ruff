# Adopt FastAPI with Dependency Injection for HTTP Endpoint Authorization: Endpoints Combine Multiple

These rules are ALWAYS ACTIVE for all FastAPI HTTP endpoint definitions using decorator-based routing (@app.get, @app.post, @app.put, @app.delete, @app.patch) and dependency injection patterns.

### Rules

- **R-FASTAPI-DI-001** MAY: Endpoints MAY combine multiple dependency injection parameters (security, pagination, query parameters) in a single function signature.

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

<enforcement>
Claude Code MUST NOT skip or defer verification. All endpoints must be verified to include security dependencies before accepting changes. CI pipeline must fail if security tests detect unauthenticated endpoints. Pull requests must be blocked until security dependencies are added to all new endpoints.
</enforcement>