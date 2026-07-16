# Adopt FastAPI Dependency Injection for Route-Level Security and Parameter Management: Route Handlers Combine

These rules are ALWAYS ACTIVE for FastAPI route handler functions decorated with @app.get(), @app.post(), @app.put(), @app.delete(), or @app.patch() that require authentication or authorization.

### Rules

- **R-FAST-001** MAY: Route handlers MAY combine multiple dependency types (Depends, Security, Query, Path) in a single function signature.
- **R-FAST-002** SHOULD: Define reusable dependency callables (e.g., get_current_user, get_oauth2_user) in a dedicated auth module for consistency.
- **R-FAST-003** SHOULD: Position Depends() parameters after required path/query parameters but before optional parameters with default values to maintain correct function signature semantics.
- **R-FAST-004** SHOULD: Use FastAPI's app.dependency_overrides dictionary in tests to mock authentication dependencies without modifying route handlers.
- **R-FAST-005** SHOULD: Leverage type hints on dependency parameters to enable automatic OpenAPI schema generation and IDE support.
- **R-FAST-006** MUST: Public endpoints intentionally lacking authentication must include a comment explaining the security decision.

### Verify

```bash
# Check for FastAPI route handlers with Depends or Security
grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | grep -c "Depends\|Security"

# Run FastAPI integration tests
python -m pytest tests/ -k fastapi -v

# Run linter checks for parameter ordering violations
ruff check --select FAST002 .
```

**Accept when:**
- All FastAPI route handlers requiring authentication declare Depends() or Security() parameters
- Linter rules (FAST002) pass without violations related to parameter ordering
- Integration tests successfully mock authentication dependencies using app.dependency_overrides
- Public endpoints without authentication include explanatory comments
- Dependency callables are defined in a dedicated auth module
- Type hints are present on all dependency parameters

<enforcement>
Claude Code MUST NOT skip or defer verification. Linter violations block PR merge until resolved. Code review feedback requires addition of appropriate Depends() or Security() parameters. Security audit flags routes lacking authentication dependencies. Exception requests for non-standard authentication patterns are reviewed by the security team.
</enforcement>