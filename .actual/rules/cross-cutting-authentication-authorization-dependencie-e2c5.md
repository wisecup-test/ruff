# Adopt FastAPI with Dependency Injection for HTTP Endpoint Authorization: Authentication Authorization Dependencies

These rules are ALWAYS ACTIVE for all FastAPI HTTP endpoint definitions and authentication/authorization implementations in this project.

### Rules

- **R-FASTAPI-AUTH-001** MUST: Authentication and authorization dependencies MUST be injected using FastAPI's Depends() or Security() functions as endpoint parameters.

### Verify

```bash
# Check for endpoints without dependency injection
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | grep -v 'Depends\|Security' && echo 'Found endpoints without dependency injection' || echo 'All endpoints use dependency injection'

# Run authentication tests
python -m pytest tests/ -k 'test_auth' -v

# Check for inline auth checks not using dependency injection
grep -r 'def get_.*(' --include='*.py' | grep -E '(current_user|oauth2_user)' | grep -v 'Depends\|Security' && echo 'Found inline auth checks' || echo 'No inline auth checks detected'
```

**Accept when:**
- All HTTP endpoints defined with FastAPI decorators include at least one security-related dependency (Depends or Security)
- Authentication and authorization logic is centralized in dependency functions, not duplicated across endpoint bodies
- Unit tests successfully override security dependencies to test endpoints without requiring full authentication infrastructure

<enforcement>
Claude Code MUST NOT skip or defer verification. All new and modified FastAPI endpoints MUST include explicit security dependencies via Depends() or Security(). CI pipeline MUST fail if security tests detect unauthenticated endpoints. Pull requests MUST be blocked until security dependencies are added to all new endpoints.
</enforcement>