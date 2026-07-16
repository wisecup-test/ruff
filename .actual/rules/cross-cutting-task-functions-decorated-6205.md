# Use @task Decorator for Airflow Task Definition with Context Access: Task Functions Decorated

These rules are ALWAYS ACTIVE for all Airflow DAG development and task definition workflows, particularly for Python functions decorated with @task from airflow.decorators that access runtime context, retrieve configuration variables, and return structured outputs.

### Rules

- **R-TASK-001** MUST: Task functions MUST be decorated with @task from airflow.decorators to register them as Airflow task operators.
- **R-TASK-002** MUST: Task functions accessing runtime context MUST declare **context parameter or call get_current_context() to access execution metadata.
- **R-TASK-003** MUST: Task functions retrieving configuration MUST use airflow.models.Variable.get() or airflow.sdk.Variable.get() with explicit default parameter or deserialize_json parameter.
- **R-TASK-004** SHOULD: Task functions returning structured data SHOULD include return type annotations (dict, Dict[str, int], Mapping, collections.abc.Mapping) to establish explicit output contracts.
- **R-TASK-005** SHOULD: Task functions accessing optional context parameters SHOULD use context.get('key', default_value) to handle missing keys gracefully.
- **R-TASK-006** SHOULD: Deprecated context keys (execution_date, tomorrow_ds, yesterday_ds, next_ds, prev_ds) SHOULD be replaced with logical_date and programmatic date offset calculations using pendulum/datetime.
- **R-TASK-007** MAY: Task decorator parameters (trigger_rule, retries, start_date, task_id) MAY be specified as decorator arguments for operational configuration.

### Verify

```bash
# Verify @task decorator usage across fixture files
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify context parameter declarations in task functions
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
- Return type annotations are present on task functions returning structured data (dict, Dict, Mapping, collections.abc.Mapping)
- Deprecated context keys are not used; logical_date is used instead of execution_date

<enforcement>
Claude Code MUST NOT skip or defer verification. Pre-commit hooks running ruff_linter with AIR202, AIR301, AIR003, AIR304 rules enabled MUST block commits on violations. CI pipeline static analysis stage MUST fail builds on linter violations. Code review MUST enforce @task decorator usage and type annotations for task return values. Violations require fix commits or documented suppression comments (# noqa: AIR###) with justification.
</enforcement>