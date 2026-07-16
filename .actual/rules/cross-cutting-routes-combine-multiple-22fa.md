# Standardize FastAPI Dependency Injection for Route Parameter Authentication: Routes Combine Multiple

These rules are ALWAYS ACTIVE for all FastAPI route handlers and endpoint definitions in this project.

### Rules

- **R-FASTAPI-001** MAY: Routes MAY combine multiple security dependencies (e.g., Depends and Security) when layered authorization is required.

### Verify

```bash
# Count routes without Depends or Security parameters
grep -r '@app\.(get|post|put|delete|patch)' --include='*.py' | xargs grep -L 'Depends\|Security' | wc -l

# Run ruff linting for FastAPI security checks
ruff check --select FAST002 crates/ruff_linter/resources/test/fixtures/fastapi/

# Extract route handler function names from a file
python -c "import ast; import sys; [print(f.name) for f in ast.parse(open(sys.argv[1]).read()).body if isinstance(f, ast.FunctionDef) and any(d.id in ['get','post','put','delete'] for d in getattr(f, 'decorator_list', []) if hasattr(d, 'id'))]" <file>
```

**Accept when:**
- All authenticated routes declare at least one Depends() or Security() parameter for authentication
- Linting checks (FAST002 or equivalent) pass with zero violations for missing authentication dependencies
- OpenAPI schema generation includes security requirements for all protected endpoints
- Public or intentionally unauthenticated routes are documented with a comment explaining why authentication is not required

<enforcement>
Claude Code MUST NOT skip or defer verification. All authenticated routes MUST declare authentication dependencies via Depends() or Security(). Violations detected in CI pipeline MUST block pull requests until remediated or explicitly exempted by security team lead.
</enforcement>