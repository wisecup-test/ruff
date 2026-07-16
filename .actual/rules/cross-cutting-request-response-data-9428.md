# Adopt FastAPI with Dependency Injection for HTTP Endpoint Authorization: Request Response Data

These rules are ALWAYS ACTIVE for all FastAPI HTTP endpoint definitions and request/response data models in this project.

### Rules

- **R-FASTAPI-001** MUST: Request/response data models MUST use Pydantic for type validation and serialization.
- **R-FASTAPI-002** MUST: All HTTP endpoints defined with FastAPI decorators (@app.get, @app.post, @app.put, @app.delete, @app.patch) MUST include at least one security-related dependency (Depends or Security).
- **R-FASTAPI-003** MUST: Authentication and authorization logic MUST be centralized in reusable dependency functions, not duplicated across endpoint bodies.
- **R-FASTAPI-004** SHOULD: Security dependencies should appear in a consistent position (recommend last) in endpoint function signatures for readability.
- **R-FASTAPI-005** SHOULD: Create reusable dependency functions (get_current_user, get_oauth2_user) in a dedicated auth module to ensure consistency across endpoints.
- **R-FASTAPI-006** MAY: Public endpoints (health checks, documentation) may be exempted from security dependencies through explicit documentation in code comments, subject to security team approval.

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
- All request/response data models use Pydantic for type validation

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement.
</enforcement>