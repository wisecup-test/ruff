# Use @task Decorator for Airflow Task Definition with Context Access: Tasks Requiring Runtime

These rules are ALWAYS ACTIVE for all Python functions decorated with @task from airflow.decorators, task functions accessing Airflow runtime context, and task functions retrieving configuration through Variable.get().

### Rules

- **R-TASK-001** MUST: Tasks requiring runtime context MUST accept **context as a parameter or use get_current_context() to access execution metadata.
- **R-TASK-002** MUST: All new task definitions MUST use @task decorator from airflow.decorators; specify operational parameters (trigger_rule, retries, start_date) as decorator arguments.
- **R-TASK-003** MUST: Task return types MUST be annotated with dict, Dict[str, int], Mapping[str, int], or collections.abc.Mapping when returning structured data to establish explicit output contracts.
- **R-TASK-004** MUST: Configuration retrieval MUST use Variable.get() with explicit default parameter or deserialize_json=True for JSON-serialized values.
- **R-TASK-005** SHOULD: Access runtime context via **context parameter in task function signature; use context.get('key', default_value) for optional context parameters to handle missing keys gracefully.
- **R-TASK-006** SHOULD: Replace deprecated context keys: use logical_date instead of execution_date; calculate date offsets programmatically using pendulum/datetime instead of relying on next_ds, prev_ds, tomorrow_ds, yesterday_ds.
- **R-TASK-007** SHOULD: Document required variables in DAG-level comments and DAG README files.

### Verify

```bash
# Verify @task decorator usage across fixture files
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify **context parameter declarations in task functions
grep -r 'def.*\*\*context' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify Variable.get() usage for configuration retrieval
grep -r 'Variable\.get' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify ruff linter test suite includes AIR202, AIR301, AIR003, AIR304 checks
python -m pytest -k 'AIR202 or AIR301 or AIR003' --collect-only | grep 'test session starts'
```

**Accept when:**
- All task functions use @task decorator from airflow.decorators (grep finds consistent @task usage across fixture files)
- Tasks accessing runtime context declare **context parameter or call get_current_context() (grep finds context access patterns)
- Configuration retrieval uses Variable.get() with appropriate parameters (grep finds Variable.get calls with default or deserialize_json parameters)
- Ruff linter test suite includes AIR202, AIR301, AIR003, AIR304 checks covering task decorator patterns (pytest collection shows test cases for these rules)
- Task return types are annotated with dict, Dict, Mapping, or collections.abc.Mapping for structured outputs
- Deprecated context keys (execution_date, tomorrow_ds, yesterday_ds) are not used; logical_date is used instead

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks running ruff_linter with AIR202, AIR301, AIR003, AIR304 rules enabled are mandatory. CI pipeline static analysis stage MUST fail builds on linter violations. Code review checklist MUST require @task decorator usage and type annotations for task return values.
</enforcement>