# Adopt FastAPI Depends for Dependency Injection in Route Handlers: Route Handlers Not

These rules are ALWAYS ACTIVE for all FastAPI route handler implementations within the codebase, including all route handlers decorated with @app.get, @app.post, @app.put, @app.delete, @app.patch, and their associated dependency functions.

### Rules

- **R-FASTAPI-DI-001** SHOULD NOT: Route handlers SHOULD NOT contain business logic directly; instead, business rules SHOULD be encoded in dependency functions that are injected via Depends().

### Verify

```bash
# Count route handlers without Depends usage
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
- CI pipeline static analysis detects zero direct imports of business logic modules within route handler files.

<enforcement>
Claude Code MUST NOT skip or defer verification of this rule. All FastAPI route handlers must be checked for proper Depends() usage before code is accepted.
</enforcement>