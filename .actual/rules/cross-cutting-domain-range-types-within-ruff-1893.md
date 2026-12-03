---
version: 2
name: cross-cutting-domain-range-types-within-ruff-1893
description: "ruff_python_index Domain Range Modeling and Query Contracts: Domain Range Types Within Ruff Python"
metadata:
  actual:
    adr_id: 1893fd6c-e114-4f24-979a-2a852699fceb
    status: accepted
    candidate_group_id: 8bddbcc5-439f-46b2-9c89-ec28dc186555
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_index
    paths:
      - src/**
---

# ruff_python_index Domain Range Modeling and Query Contracts: Domain Range Types Within Ruff Python

Scope: applies to `crates/ruff_python_index/src/**`.

These rules are ALWAYS ACTIVE for:
- Source code interval and range modeling data structures within ruff_python_index.
- Domain entities representing multiline ranges and interpolated string ranges that require spatial intersection or hierarchy resolution.

### Rules

- **R-1893FD6C-001** MUST: Domain range types within ruff_python_index MUST derive standard trait implementations to ensure uniform structural comparisons and representations across domain models.

### Verify

- Discover and execute the project test suite covering domain range indexing contracts.
- Discover and execute the static analysis validation suite to verify trait derivations and public contract compliance.
- Discover and run the project formatting and linting suite to ensure compliance with codebase conventions.

**Accept when:**

- All unit and integration tests covering range querying methods pass successfully without errors.
- Domain range structures implement required derived traits and satisfy public query contracts including intersects and contains_range.
- Repository verification scripts complete with zero failures and zero lint warnings.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline execution across all pull requests.
- Verified by: Peer code review verifying adherence to domain modeling contracts and trait derivations.
- Violation handling: Continuous integration checks block pull requests with failing domain range test suites or lint violations.
- Violation handling: Code review changes requested for pull requests exposing raw interval arithmetic instead of public domain query contracts.
- Exception process: Submit an architectural review request detailing the performance rationale for bypassing domain range query contracts.
- Exception process: Document temporary exceptions with explicit issue tracker references and obtain approval from the core engineering team.
</enforcement>
