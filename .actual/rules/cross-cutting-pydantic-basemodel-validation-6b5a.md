# Adopt FastAPI Depends for Dependency Injection in Route Handlers: Pydantic Basemodel Validation

These rules are ALWAYS ACTIVE for all FastAPI route handler implementations within the codebase, including route handlers decorated with @app.get, @app.post, @app.put, @app.delete, @app.patch, dependency functions that provide business logic, validation, authentication, authorization, or external service access, and Pydantic validation models used in conjunction with route handlers.

### Rules

- **R-FASTAPI-DI-001** SHOULD: Pydantic BaseModel validation classes SHOULD be integrated with Depends() when complex request validation logic requires dependency injection for validation rules.

### Verify

```bash
# Detect route handlers without Depends usage
grep -r "@app\.\(get\|post\|put\|delete\|patch\)" --include="*.py" | xargs grep -L "Depends" | wc -l

# Find async route handlers in routes directory
python -c "import ast; import sys; [print(f) for f in sys.argv[1:] if any(isinstance(n, ast.AsyncFunctionDef) for n in ast.walk(ast.parse(open(f).read())))]" $(find . -name "*.py" -path "*/routes/*")

# Run ruff linter for FastAPI dependency injection violations
ruff check --select FAST003 crates/ruff_linter/resources/test/fixtures/fastapi/
```

**Accept when:**
- All FastAPI route handlers use Depends() for injecting business logic, validation, and external dependencies, with zero route handlers containing direct instantiation of business logic classes.
- Dependency functions are organized in separate modules with clear naming conventions and type hints, enabling automatic OpenAPI documentation generation.
- Test suites demonstrate use of FastAPI's dependency override mechanism to inject mocks, with test coverage exceeding 80% for route handlers.

<enforcement>
Claude Code MUST NOT skip or defer verification. Violations detected by ruff FAST003 or manual inspection MUST be resolved before code acceptance.
</enforcement>