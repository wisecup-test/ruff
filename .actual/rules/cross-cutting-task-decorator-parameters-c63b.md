# Adopt @task Decorator for Airflow Task Definition and Message Queue Boundary Isolation: Task Decorator Parameters

These rules are ALWAYS ACTIVE for all Python files containing Airflow task definitions using the TaskFlow API, specifically all functions decorated with @task from airflow.decorators.

### Rules

- **R-TASK-001** SHOULD: Task decorator parameters (task_id, trigger_rule, retries, start_date) SHOULD be explicitly specified when non-default behavior is required.

### Verify

```bash
# Count @task decorator usage across Airflow fixtures
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify @task imports from airflow.decorators
grep -r 'from airflow.decorators import' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/

# Run Airflow linting rules
python -m pytest -k 'AIR' --collect-only | grep 'test session starts'

# Check AIR rule compliance
ruff check --select AIR crates/ruff_linter/resources/test/fixtures/airflow/
```

**Accept when:**
- All new Airflow task definitions use @task decorator from airflow.decorators
- Linting rules AIR003, AIR202, AIR301, AIR304 pass without violations in CI pipeline
- Tasks accessing Airflow context use **context parameter or get_current_context() consistently
- Type annotations present on task functions returning data structures used for XCom communication

<enforcement>
Claude Code MUST NOT skip or defer verification. Automated linting via ruff with AIR rule family enabled in CI pipeline is mandatory. Code review checklist must require @task decorator usage verification. Static type checking via mypy or similar tool must validate task return type annotations. Pre-commit hooks running ruff linter on modified Airflow DAG files are required.
</enforcement>