# Adopt FastAPI Depends for Dependency Injection in Route Handlers: Route Handlers Declare

These rules are ALWAYS ACTIVE for all FastAPI route handler implementations within the codebase, including all route handlers decorated with @app.get, @app.post, @app.put, @app.delete, @app.patch, dependency functions that provide business logic, validation, authentication, authorization, or external service access, and Pydantic validation models used in conjunction with route handlers.

### Rules

- **R-FASTAPI-DI-001** SHOULD: Route handlers SHOULD declare dependencies as function parameters with type annotations and default values using Depends(), making dependencies explicit in the function signature.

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
- CI pipeline static analysis detects zero direct imports of business logic modules within route handler files.

<enforcement>
Claude Code MUST NOT skip or defer verification. All route handlers must be checked for proper Depends() usage before accepting changes. Violations must be corrected or documented as exceptions (EXC-001 or EXC-002) with tech lead approval.
</enforcement>