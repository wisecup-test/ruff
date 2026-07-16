# Adopt @task Decorator for Airflow Task Definition and Message Queue Boundary Isolation: Tasks Requiring Inter

These rules are ALWAYS ACTIVE for all Python files containing Airflow task definitions using the TaskFlow API, particularly those decorated with @task from airflow.decorators and implementing inter-task communication patterns.

### Rules

- **R-AIR-001** MUST: All task definitions requiring inter-task communication MUST use explicit return values and XCom patterns rather than shared state.
- **R-AIR-002** SHOULD: Tasks accessing Airflow context SHOULD use the **context parameter or get_current_context() consistently.
- **R-AIR-003** SHOULD: Task functions returning data structures used for XCom communication SHOULD include type annotations using typing module types (Dict, Mapping) or built-in types (dict).
- **R-AIR-004** SHOULD: Task definitions SHOULD specify task_id parameter explicitly when the task function name does not clearly convey task purpose.
- **R-AIR-005** SHOULD: Non-default triggering behavior SHOULD be declared via trigger_rule parameter with valid values ('all_success', 'all_failed', 'all_done', 'none_failed_or_skipped').
- **R-AIR-006** MUST: Deprecated context keys MUST NOT be used; migrate to logical_date instead of execution_date and use data_interval_start/end for date ranges.

### Verify

```bash
# Count @task decorator usage across Airflow fixtures
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify airflow.decorators imports
grep -r 'from airflow.decorators import' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/

# Run Airflow linting tests
python -m pytest -k 'AIR' --collect-only | grep 'test session starts'

# Check AIR rule compliance
ruff check --select AIR crates/ruff_linter/resources/test/fixtures/airflow/
```

**Accept when:**
- All new Airflow task definitions use @task decorator from airflow.decorators
- Linting rules AIR003, AIR202, AIR301, AIR304 pass without violations in CI pipeline
- Tasks accessing Airflow context use **context parameter or get_current_context() consistently
- Type annotations are present on task functions returning data structures used for XCom communication
- No deprecated context keys (execution_date) are used; logical_date and data_interval_start/end are preferred
- Task definitions with non-default triggering behavior explicitly declare trigger_rule parameter

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All Airflow task definitions must be validated against R-AIR-001 through R-AIR-006 before acceptance. Violations must be flagged and remediation guidance provided.
</enforcement>