---
version: 2
name: cross-cutting-systems-requiring-structural-interface-t-cbb3
description: "Adoption of ty_extensions Protocol and Contract Definitions: Systems Requiring Structural Interface Typing Sequence"
metadata:
  actual:
    adr_id: cbb3c830-3b6c-4766-b183-782fc10f2a57
    status: accepted
    candidate_group_id: 9cefa303-c2f6-4e0d-82d9-59f836a843ea
    evidence:
      source: deep
  scope:
    root: crates/ty_vendored
    paths:
      - ty_extensions/**
---

# Adoption of ty_extensions Protocol and Contract Definitions: Systems Requiring Structural Interface Typing Sequence

Scope: applies to `crates/ty_vendored/ty_extensions/**`.

These rules are ALWAYS ACTIVE for:
- Type interface declarations requiring structural compatibility with standard sequence and mapping abstractions.
- Static contract assertions and subtype implication checks.

### Rules

- **R-CBB3C830-001** MUST: Systems requiring structural interface typing for sequence and mapping representations MUST import protocols and contract assertions from the ty_extensions module rather than defining custom ad-hoc interface protocols.

### Verify

- Discover and run the project type checking verification task to validate protocol conformance and contract assertions.
- Discover and run the automated test suite to ensure runtime behaviors conform to structural protocol expectations.

**Accept when:**

- Static type checking completes with zero errors across all protocol definitions and contract assertions.
- All automated test suites pass without regression in protocol-dependent modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks executed in the continuous integration pipeline.
- Verified by: Peer code review verifying adherence to protocol definitions and contract assertions.
- Violation handling: Pull requests with failing static analysis or unapproved ad-hoc protocols are blocked from merging.
- Violation handling: Non-conforming type signatures must be refactored to use established protocol definitions.
- Exception process: Submit an architecture exception request detailing why the centralized protocol is incompatible, requiring sign-off from the technical lead.
</enforcement>
