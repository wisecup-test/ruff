# Adopt @task Decorator for Airflow Task Definition and Message Queue Boundary Isolation: Tasks Not Use

These rules are ALWAYS ACTIVE for all Python files containing Airflow task definitions using the TaskFlow API, particularly those decorated with @task from airflow.decorators.

### Rules

- **R-AIR-001** MUST_NOT: Tasks MUST NOT use Variable.get() calls at DAG definition time; variable access MUST occur within task execution context.

### Verify

```bash
# Count @task decorator usage across Airflow test fixtures
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify @task imports from airflow.decorators
grep -r 'from airflow.decorators import' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/

# Run Airflow linting rule tests
python -m pytest -k 'AIR' --collect-only | grep 'test session starts'

# Check for AIR rule violations
ruff check --select AIR crates/ruff_linter/resources/test/fixtures/airflow/
```

**Accept when:**
- All new Airflow task definitions use @task decorator from airflow.decorators
- Linting rules AIR003, AIR202, AIR301, AIR304 pass without violations in CI pipeline
- Tasks accessing Airflow context use **context parameter or get_current_context() consistently
- Type annotations present on task functions returning data structures used for XCom communication
- No Variable.get() calls detected at DAG definition time (outside task execution context)

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory and must be enforced via automated linting (ruff AIR rule family), code review, and pre-commit hooks.
</enforcement>