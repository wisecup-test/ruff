# Standardize FastAPI Dependency Injection for Route Parameter Authentication: Route Handlers Not

These rules are ALWAYS ACTIVE for all FastAPI route handler files that define authenticated endpoints using the `@app.get`, `@app.post`, `@app.put`, `@app.delete`, or `@app.patch` decorators.

### Rules

- **R-FAST-001** MUST NOT: Route handlers MUST NOT implement manual authentication logic when framework dependency injection is available. Authentication and authorization context MUST be injected via FastAPI's `Depends()` or `Security()` mechanisms.

### Verify

```bash
# Count routes without Depends or Security parameters
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | xargs grep -L 'Depends\|Security' | wc -l

# Run linting checks for missing authentication dependencies
ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/

# Extract route handler function names to verify dependency injection
python -c "import ast; import sys; [print(f.name) for f in ast.parse(open(sys.argv[1]).read()).body if isinstance(f, ast.FunctionDef) and any(d.id in ['get','post','put','delete'] for d in getattr(f, 'decorator_list', []) if hasattr(d, 'id'))]" <file>
```

**Accept when:**
- All authenticated routes declare at least one `Depends()` or `Security()` parameter for authentication
- Linting checks (FAST002 or equivalent) pass with zero violations for missing authentication dependencies
- OpenAPI schema generation includes security requirements for all protected endpoints
- Public or intentionally unauthenticated routes are documented with a comment explaining why authentication is not required
- Exception requests are approved by security team lead and documented in route docstring
- Exempted routes are tracked in a security exceptions registry with periodic review

<enforcement>
Claude Code MUST NOT skip or defer verification. All authenticated FastAPI routes MUST declare authentication dependencies via `Depends()` or `Security()`. Routes without authentication must be explicitly exempted with documented justification. CI pipeline MUST fail if linting detects routes missing required authentication dependencies.
</enforcement>