# Adopt FastAPI with Dependency Injection for HTTP Endpoint Authorization: Security Related Parameters

These rules are ALWAYS ACTIVE for all FastAPI HTTP endpoint definitions and authentication/authorization implementations in this project.

### Rules

- **R-FASTAPI-SEC-001** MUST: Security-related parameters (current_user, oauth2_user) MUST be declared with type annotations and dependency injection using FastAPI's Depends() or Security(), not retrieved inline within endpoint logic.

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
- No inline authentication checks are detected in endpoint function bodies

<enforcement>
Claude Code MUST NOT skip or defer verification. All FastAPI endpoints MUST declare security dependencies explicitly. Violations block CI pipeline and require security team approval for exceptions.
</enforcement>