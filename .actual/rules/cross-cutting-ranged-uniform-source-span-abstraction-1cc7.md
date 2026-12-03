---
version: 2
name: cross-cutting-ranged-uniform-source-span-abstraction-1cc7
description: "Adoption of ruff_text_size::Ranged for Uniform Source Span Abstraction: Test Fixtures Synthetic Syntax Node Builders"
metadata:
  actual:
    adr_id: 1cc7c9b5-fa58-4f37-a338-4e6363b7a7eb
    status: accepted
    candidate_group_id: bd9f8302-3090-43eb-bd7c-26c9ec2a0f10
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/**
---

# Adoption of ruff_text_size::Ranged for Uniform Source Span Abstraction: Test Fixtures Synthetic Syntax Node Builders

Scope: applies to `crates/ruff_python_formatter/src/**`.

These rules are ALWAYS ACTIVE for:
- All formatting implementations, AST node formatters, trivia handlers, and comment association modules within the formatting engine.
- Shared syntax tree definitions and intermediate representation structures that define source text spans.

### Rules

- **R-1CC7C9B5-001** MAY: Test fixtures and synthetic syntax node builders MAY construct explicit ranges directly using ruff_text_size primitives when validating isolated formatting operations.

### Verify

- Discover and run the repository build validation script to ensure all syntax nodes satisfy coordinate trait constraints.
- Discover and execute the repository unit and snapshot test suites to verify that formatting range calculations and comment alignments match expected outputs.

**Accept when:**

- All AST nodes and syntax elements queried for boundaries implement ruff_text_size::Ranged without compiler warnings or type errors.
- Snapshot and formatting regression test suites pass across all syntax formatting modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test passes enforcing trait implementations and snapshot match.
- Verified by: Automated static analysis and compiler trait adherence verification.
- Verified by: Code review validation for any new AST construct or formatting handler.
- Violation handling: Pull requests introducing direct coordinate field access or missing coordinate trait implementations will be blocked at compile time or during automated review.
- Violation handling: Code review rejections requiring refactoring to use the standardized coordinate trait interface.
- Exception process: Exceptions must be requested via issue tracker and approved by the architecture review team with documented justification.
</enforcement>
