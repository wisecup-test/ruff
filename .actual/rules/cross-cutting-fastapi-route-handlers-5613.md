# Adopt FastAPI Depends for Dependency Injection in Route Handlers: Fastapi Route Handlers

These rules are ALWAYS ACTIVE for all FastAPI route handler implementations within the codebase, including all route handlers decorated with @app.get, @app.post, @app.put, @app.delete, @app.patch, dependency functions that provide business logic, validation, authentication, authorization, or external service access, and Pydantic validation models used in conjunction with route handlers.

### Rules

- **R-FASTAPI-DI-001** MUST: All FastAPI route handlers MUST use the Depends() function from fastapi to declare dependencies rather than directly instantiating or importing business logic components within handler bodies.

### Verify

```bash
# Check for route handlers without Depends usage
grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | xargs grep -L "Depends" | wc -l

# Identify async route handlers in routes directory
python -c "import ast; import sys; [print(f) for f in sys.argv[1:] if any(isinstance(n, ast.AsyncFunctionDef) for n in ast.walk(ast.parse(open(f).read())))]" $(find . -name "*.py" -path "*/routes/*")

# Run ruff linter with FastAPI-specific rules
ruff check --select FAST003 .
```

**Accept when:**
- All FastAPI route handlers use Depends() for injecting business logic, validation, and external dependencies, with zero route handlers containing direct instantiation of business logic classes.
- Dependency functions are organized in separate modules with clear naming conventions and type hints, enabling automatic OpenAPI documentation generation.
- Test suites demonstrate use of FastAPI's dependency override mechanism to inject mocks, with test coverage exceeding 80% for route handlers.
- Ruff FAST003 violations are zero across all route handler files.

<enforcement>
Claude Code MUST NOT skip or defer verification. All FastAPI route handlers must be audited for compliance with R-FASTAPI-DI-001 before accepting changes.
</enforcement>