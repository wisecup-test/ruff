# Adopt @task Decorator for Airflow Task Definition and Message Queue Boundary Isolation: Tasks That Access

These rules are ALWAYS ACTIVE for all Python functions decorated with @task from airflow.decorators, all TaskFlow API implementations within Airflow DAGs, and task functions accessing Airflow context variables or runtime state.

### Rules

- **R-AIR-TASK-001** MUST: Tasks that access Airflow context MUST accept **context parameter or use get_current_context() from airflow.operators.python.
- **R-AIR-TASK-002** MUST: All new Airflow task definitions use @task decorator from airflow.decorators.
- **R-AIR-TASK-003** SHOULD: Add type annotations to task return values using typing module types (Dict, Mapping) or built-in types (dict) for XCom contract clarity.
- **R-AIR-TASK-004** SHOULD: Specify task_id parameter explicitly when task function name does not clearly convey task purpose.
- **R-AIR-TASK-005** SHOULD: Use trigger_rule parameter for non-default triggering behavior; valid values include 'all_success', 'all_failed', 'all_done', 'none_failed_or_skipped'.
- **R-AIR-TASK-006** MUST: Avoid accessing deprecated context keys; migrate to logical_date instead of execution_date, use data_interval_start/end for date ranges.

### Verify

```bash
# Count @task decorator usage
grep -r '@task' --include='*.py' . | wc -l

# Verify airflow.decorators imports
grep -r 'from airflow.decorators import' --include='*.py' .

# Run Airflow linting rules
python -m pytest -k 'AIR' --collect-only | grep 'test session starts'

# Check for AIR rule violations
ruff check --select AIR .

# Verify context parameter usage in @task functions
grep -A 5 '@task' --include='*.py' . | grep -E '(\*\*context|get_current_context)'

# Verify type annotations on task returns
grep -A 3 '@task' --include='*.py' . | grep -E '(-> Dict|-> Mapping|-> dict)'
```

**Accept when:**
- All new Airflow task definitions use @task decorator from airflow.decorators
- Linting rules AIR003, AIR202, AIR301, AIR304 pass without violations in CI pipeline
- Tasks accessing Airflow context use **context parameter or get_current_context() consistently
- Type annotations present on task functions returning data structures used for XCom communication
- No deprecated context keys (execution_date) are used; logical_date and data_interval_start/end are preferred
- task_id parameters are explicitly specified for tasks where function name does not clearly convey purpose

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for Airflow task definitions within scope. Violations block merge in CI pipeline.
</enforcement>