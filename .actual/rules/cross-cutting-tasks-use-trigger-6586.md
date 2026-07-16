# Adopt @task Decorator for Airflow Task Definition and Message Queue Boundary Isolation: Tasks Use Trigger

These rules are ALWAYS ACTIVE for all Python files containing Airflow task definitions using the TaskFlow API, specifically functions decorated with @task from airflow.decorators.

### Rules

- **R-AIR-TASK-001** MAY: Tasks MAY use trigger_rule parameter to specify non-default task triggering behavior (e.g., all_success, none_failed_or_skipped).

### Verify

```bash
# Count @task decorator usage across Airflow fixtures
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
- Tasks using non-default triggering behavior explicitly declare trigger_rule parameter

<enforcement>
Claude Code MUST NOT skip or defer verification. All Airflow task definitions must be validated against these rules during code review and CI pipeline execution.
</enforcement>