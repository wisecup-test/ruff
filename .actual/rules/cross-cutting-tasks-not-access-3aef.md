# Adopt @task Decorator for Airflow Task Definition and Message Queue Boundary Isolation: Tasks Not Access

These rules are ALWAYS ACTIVE for all Python functions decorated with @task from airflow.decorators, all TaskFlow API implementations within Airflow DAGs, task functions accessing Airflow context variables or runtime state, task functions performing Variable.get() operations, and task functions with explicit return values used for XCom communication.

### Rules

- **R-AIR-TASK-001** MUST_NOT: Tasks MUST NOT access deprecated context keys (execution_date, next_ds, next_ds_nodash, next_execution_date, prev_ds, prev_ds_nodash, prev_execution_date, prev_execution_date_success, tomorrow_ds, yesterday_ds, yesterday_ds_nodash) without migration plan.

### Verify

```bash
# Count @task decorator usage across Airflow fixtures
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify @task imports from airflow.decorators
grep -r 'from airflow.decorators import' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/

# Run Airflow linting tests
python -m pytest -k 'AIR' --collect-only | grep 'test session starts'

# Check for AIR rule violations
ruff check --select AIR crates/ruff_linter/resources/test/fixtures/airflow/

# Detect deprecated context key usage
grep -r 'execution_date\|next_ds\|next_ds_nodash\|next_execution_date\|prev_ds\|prev_ds_nodash\|prev_execution_date\|prev_execution_date_success\|tomorrow_ds\|yesterday_ds\|yesterday_ds_nodash' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | grep -v 'deprecated\|migration'
```

**Accept when:**
- All new Airflow task definitions use @task decorator from airflow.decorators
- Linting rules AIR003, AIR202, AIR301, AIR304 pass without violations in CI pipeline
- Tasks accessing Airflow context use **context parameter or get_current_context() consistently
- Type annotations present on task functions returning data structures used for XCom communication
- No deprecated context keys (execution_date, next_ds, etc.) are accessed without documented migration plan
- Tasks use logical_date instead of execution_date and data_interval_start/end for date ranges

<enforcement>
Claude Code MUST NOT skip or defer verification. All Airflow task definitions must be validated against these rules before acceptance. Violations of R-AIR-TASK-001 MUST block merge in CI pipeline.
</enforcement>