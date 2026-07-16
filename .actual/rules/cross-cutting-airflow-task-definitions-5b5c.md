# Adopt @task Decorator for Airflow Task Definition and Message Queue Boundary Isolation: Airflow Task Definitions

These rules are ALWAYS ACTIVE for all Airflow task definitions and apply to all DAG implementations using the TaskFlow API.

### Rules

- **R-AIR-TASK-001** MUST: All Airflow task definitions MUST use the @task decorator from airflow.decorators to establish task boundaries.

### Verify

```bash
# Count @task decorator usage across Airflow fixtures
grep -r '@task' --include='*.py' crates/ruff_linter/resources/test/fixtures/airflow/ | wc -l

# Verify airflow.decorators imports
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

<enforcement>
Claude Code MUST NOT skip or defer verification. Automated linting via ruff with AIR rule family enabled in CI pipeline is mandatory. Code review and static type checking must validate compliance before merge.
</enforcement>