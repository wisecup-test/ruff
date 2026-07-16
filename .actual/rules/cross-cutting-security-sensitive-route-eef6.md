# Adopt FastAPI Dependency Injection for Route-Level Security and Parameter Management: Security Sensitive Route

These rules are ALWAYS ACTIVE for FastAPI route handler functions decorated with @app.get(), @app.post(), @app.put(), @app.delete(), or @app.patch() that implement authentication and authorization logic.

### Rules

- **R-FAST-001** MUST: Security-sensitive route handlers MUST use Security() for OAuth2 or security scheme dependencies that require scope validation.

### Verify

```bash
# Check for FastAPI route handlers with Depends or Security usage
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
- Public endpoints intentionally lacking authentication include explanatory comments

<enforcement>
Claude Code MUST NOT skip or defer verification. Linter violations block PR merge until resolved. Code review feedback requires addition of appropriate Depends() or Security() parameters. Security audit flags routes lacking authentication dependencies.
</enforcement>