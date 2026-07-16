# Adopt FastAPI Dependency Injection for Route-Level Security and Parameter Management: Fastapi Route Handlers

These rules are ALWAYS ACTIVE for FastAPI route handler functions decorated with @app.get(), @app.post(), @app.put(), @app.delete(), or @app.patch() that require authentication or authorization.

### Rules

- **R-FAST-001** MUST: FastAPI route handlers requiring authentication MUST declare dependency parameters using Depends() or Security() with appropriate authentication callables.

### Verify

```bash
# Check for FastAPI route handlers with Depends/Security usage
grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | grep -c "Depends\|Security"

# Run FastAPI integration tests
python -m pytest tests/ -k fastapi -v

# Run linter checks for FastAPI patterns
ruff check --select FAST002 .
```

**Accept when:**
- All FastAPI route handlers requiring authentication declare Depends() or Security() parameters
- Linter rules (FAST002) pass without violations related to parameter ordering
- Integration tests successfully mock authentication dependencies using app.dependency_overrides
- Public endpoints intentionally lacking authentication include explanatory comments

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. Linter violations block PR merge until resolved. Code review must validate appropriate Depends() or Security() parameters are present on protected routes.
</enforcement>