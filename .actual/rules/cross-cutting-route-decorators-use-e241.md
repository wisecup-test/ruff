# Adopt FastAPI Dependency Injection for Route-Level Security and Parameter Management: Route Decorators Use

These rules are ALWAYS ACTIVE for all FastAPI route handler functions decorated with @app.get(), @app.post(), @app.put(), @app.delete(), or @app.patch(), and for integration test fixtures validating FastAPI route behavior.

### Rules

- **R-FAST-001** MUST: Route decorators MUST use the @app.get(), @app.post(), or equivalent method decorators with explicit path strings.
- **R-FAST-002** MUST: Authentication and authorization logic MUST be injected via Depends() or Security() parameters in route handler function signatures.
- **R-FAST-003** SHOULD: Position Depends() parameters after required path/query parameters but before optional parameters with default values to maintain correct function signature semantics.
- **R-FAST-004** SHOULD: Define reusable dependency callables (e.g., get_current_user, get_oauth2_user) in a dedicated auth module for consistency.
- **R-FAST-005** MAY: Public endpoints intentionally lacking authentication MUST include a comment explaining the security decision.

### Verify

```bash
# Check for FastAPI route decorators with Depends/Security usage
grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | grep -c "Depends\|Security"

# Run FastAPI integration tests
python -m pytest tests/ -k fastapi -v

# Run ruff linter with FAST002 rule
ruff check --select FAST002 .
```

**Accept when:**
- All FastAPI route handlers requiring authentication declare Depends() or Security() parameters
- Linter rules (FAST002) pass without violations related to parameter ordering
- Integration tests successfully mock authentication dependencies using app.dependency_overrides
- Public endpoints lacking authentication include explanatory comments
- Dependency callables are defined in a dedicated auth module and reused across routes

<enforcement>
Claude Code MUST NOT skip or defer verification. Linter violations block PR merge until resolved. Code review feedback requires addition of appropriate Depends() or Security() parameters. Security audit flags routes lacking authentication dependencies. Exception requests for non-standard authentication patterns are reviewed by the security team.
</enforcement>