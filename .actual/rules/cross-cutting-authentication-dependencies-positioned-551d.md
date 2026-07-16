# Adopt FastAPI Dependency Injection for Route-Level Security and Parameter Management: Authentication Dependencies Positioned

These rules are ALWAYS ACTIVE for FastAPI route handler functions decorated with @app.get(), @app.post(), @app.put(), @app.delete(), or @app.patch(), and for integration test fixtures validating FastAPI route behavior with authentication and authorization logic injected via Depends() or Security().

### Rules

- **R-FAST-001** SHOULD: Authentication dependencies SHOULD be positioned after required path/query parameters but before optional parameters with defaults in function signatures.

### Verify

```bash
# Verify FastAPI routes use Depends or Security for authentication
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
- Public endpoints intentionally lacking authentication include explanatory comments

<enforcement>
Claude Code MUST NOT skip or defer verification. Linter violations block PR merge until resolved. Code review feedback requires addition of appropriate Depends() or Security() parameters. Security audit flags routes lacking authentication dependencies. Exception requests for non-standard authentication patterns are reviewed by the security team and documented in security architecture documentation.
</enforcement>