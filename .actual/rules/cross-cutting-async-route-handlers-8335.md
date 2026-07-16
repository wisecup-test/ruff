# Adopt FastAPI Depends for Dependency Injection in Route Handlers: Async Route Handlers

These rules are ALWAYS ACTIVE for all FastAPI route handler implementations within the codebase, specifically async route handlers (async def) decorated with @app.get, @app.post, @app.put, @app.delete, or @app.patch that require dependency injection.

### Rules

- **R-FASTAPI-DI-001** MUST: All async route handlers (async def) MUST use dependency functions that are compatible with async execution, either as async def dependencies or sync functions that FastAPI can safely execute.

### Verify

```bash
# Check for route handlers without Depends usage
grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | xargs grep -L "Depends" | wc -l

# Identify async route handlers in routes directory
python -c "import ast; import sys; [print(f) for f in sys.argv[1:] if any(isinstance(n, ast.AsyncFunctionDef) for n in ast.walk(ast.parse(open(f).read())))]" $(find . -name "*.py" -path "*/routes/*")

# Run ruff linter for FastAPI dependency injection violations
ruff check --select FAST003 crates/ruff_linter/resources/test/fixtures/fastapi/
```

**Accept when:**
- All FastAPI route handlers use Depends() for injecting business logic, validation, and external dependencies, with zero route handlers containing direct instantiation of business logic classes.
- Dependency functions are organized in separate modules with clear naming conventions and type hints, enabling automatic OpenAPI documentation generation.
- Test suites demonstrate use of FastAPI's dependency override mechanism to inject mocks, with test coverage exceeding 80% for route handlers.
- All async route handlers have dependency functions that are either async def or sync functions compatible with FastAPI's execution model.

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All FastAPI route handlers must be checked for proper Depends() usage and async compatibility before code is accepted.
</enforcement>