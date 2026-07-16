# Adopt FastAPI Depends for Dependency Injection in Route Handlers: Path Parameters Defined

These rules are ALWAYS ACTIVE for all FastAPI route handler implementations within the codebase, including all route handlers decorated with @app.get, @app.post, @app.put, @app.delete, @app.patch, and their associated dependency functions.

### Rules

- **R-FASTAPI-DI-001** MUST: Path parameters defined in route decorators (e.g., {thing_id}, {isbn}) MUST NOT be duplicated in Depends() dependency functions unless the dependency explicitly requires access to those parameters.

### Verify

```bash
# Check for route handlers without Depends usage
grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | xargs grep -L "Depends" | wc -l

# Identify async route handlers in routes directory
python -c "import ast; import sys; [print(f) for f in sys.argv[1:] if any(isinstance(n, ast.AsyncFunctionDef) for n in ast.walk(ast.parse(open(f).read())))]" $(find . -name "*.py" -path "*/routes/*")

# Run ruff linter for FastAPI dependency injection violations
ruff check --select FAST003 .
```

**Accept when:**
- All FastAPI route handlers use Depends() for injecting business logic, validation, and external dependencies, with zero route handlers containing direct instantiation of business logic classes.
- Dependency functions are organized in separate modules with clear naming conventions and type hints, enabling automatic OpenAPI documentation generation.
- Test suites demonstrate use of FastAPI's dependency override mechanism to inject mocks, with test coverage exceeding 80% for route handlers.
- Path parameters in route decorators are not duplicated in Depends() function signatures unless explicitly required by the dependency logic.

<enforcement>
Claude Code MUST NOT skip or defer verification. Violations detected by ruff FAST003 or manual inspection MUST be resolved before code acceptance. Pull requests with route handlers lacking proper dependency injection or duplicating path parameters MUST be blocked until corrected.
</enforcement>