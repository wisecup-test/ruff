# Standardize FastAPI Dependency Injection for Route Parameter Authentication: Authentication Dependency Parameters

These rules are ALWAYS ACTIVE for all FastAPI route handlers and endpoint definitions in this project.

### Rules

- **R-FASTAPI-AUTH-001** SHOULD: Authentication dependency parameters SHOULD be positioned after business logic parameters in the function signature for consistency.

### Verify

```bash
# Count routes without Depends or Security parameters
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | xargs grep -L 'Depends\|Security' | wc -l

# Run ruff linting for FastAPI authentication checks
ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/

# Extract and list route handler functions from a file
python -c "import ast; import sys; [print(f.name) for f in ast.parse(open(sys.argv[1]).read()).body if isinstance(f, ast.FunctionDef) and any(d.id in ['get','post','put','delete'] for d in getattr(f, 'decorator_list', []) if hasattr(d, 'id'))]" <file>
```

**Accept when:**
- All authenticated routes declare at least one Depends() or Security() parameter for authentication
- Linting checks (FAST002 or equivalent) pass with zero violations for missing authentication dependencies
- OpenAPI schema generation includes security requirements for all protected endpoints
- Authentication parameters appear after business logic parameters (skip, limit, etc.) in function signatures
- Public or intentionally unauthenticated routes are documented with explanatory comments

<enforcement>
Claude Code MUST NOT skip or defer verification. All authenticated routes MUST include explicit Depends() or Security() parameters. Violations detected in CI pipeline MUST block pull requests until remediated or explicitly exempted by security team.
</enforcement>