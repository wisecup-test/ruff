---
version: 2
name: b2a2d6b3-c7b2-471a-8f9c-b43893738850-adoption-of-crate-comments-for-ast-comment-placement-and-association-system-decouple-comment-handling-abstract-syntax
description: "Adoption of crate::comments for AST Comment Placement and Association: System Decouple Comment Handling Abstract Syntax"
metadata:
  actual:
    adr_id: b2a2d6b3-c7b2-471a-8f9c-b43893738850
    status: accepted
    candidate_group_id: 61d781ae-5c42-4504-9a0d-1a05f6402b84
    evidence:
      source: deep
  scope:
    root: crates/ruff_python_formatter
    paths:
      - src/comments/**
---

# Adoption of crate::comments for AST Comment Placement and Association: System Decouple Comment Handling Abstract Syntax

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `crates/ruff_python_formatter`

Applies to:
- `src/comments/**`

## Context

- Syntax tree nodes in source code formatters often omit non-semantic tokens such as comments and whitespace trivia to maintain concise tree representations.
- Preserving comments during source formatting requires tracking comment ranges relative to surrounding syntax nodes and categorizing placements as leading, trailing, or dangling.
- Directly embedding comments into syntax tree nodes increases memory footprints and complicates compiler and parser stages that do not require comment metadata.
- The formatting subsystem establishes a dedicated comment association architecture in crate::comments that maps trivia ranges to syntax nodes through stream peekability and equality keys.

## Problem Statement

Source code formatting requires preserving developer comments and positioning them accurately relative to syntax structures without polluting core AST node structures with formatting trivia. Without a dedicated comment association subsystem, AST nodes must either store comment vectors directly—complicating compiler passes—or formatters must rely on fragile heuristic regex passes that risk misplacing comments across block boundaries.

## Decision

- **R-B2A2D6B3-001** MUST: The system MUST decouple comment handling from Abstract Syntax Tree node schemas by implementing comment association through the crate::comments module, utilizing Comments::from_ast and visitor::collect_comments to associate source trivia with syntax nodes without modifying syntax node definitions.

## Policy Block

In scope:

- Formatting pipelines where source comments and syntactic trivia must be preserved across parsing and formatting passes.
- AST visitor implementations that inspect syntax node spans to associate adjacent or dangling comments.

Out of scope:

- Formatting passes that operate solely on whitespace normalization without trivia repositioning.
- Linter rules that inspect comment contents directly from token streams without requiring AST node association.

## Rationale

- Associating comments externally via Comments::from_ast and NodeRefEqualityKey maintains separation of concerns between syntax tree parsing and formatting trivia management.
- Utilizing std::iter::Peekable enables linear-time single-pass traversal over comments and AST nodes, matching comments to node spans based on source code offsets.
- Encapsulating placement rules in place_comment ensures consistent handling of edge cases, including parenthesized expressions, match cases, and trailing branch comments.

## Consequences

Positive:

- Abstract Syntax Tree data structures remain lightweight and completely unencumbered by comment or trivia storage.
- Comment placement heuristics are centralized and testable in isolation through snapshot-driven comment test harnesses.
- Consistent leading, trailing, and dangling comment association is enforced across all language syntax constructs.

Negative:

- Querying comments for a given syntax node introduces hashing and lookup overhead via node identity keys during formatting passes.
- Comment association routines must explicitly manage complex edge-case heuristics to prevent accidental comment migration across syntax boundaries.

## Alternatives

- Embedding comment lists directly into Abstract Syntax Tree node data definitions during parsing (rejected)
  Rejected because: Pollutes core syntax tree representations with formatting-specific trivia, increases memory consumption across all compiler passes, and complicates parser maintenance.
  When valid: Small domain-specific languages with minimal syntax node variations where tree memory overhead is negligible.
- Regex-based post-formatting comment reinsertion into formatted output streams (rejected)
  Rejected because: Lacks syntactic context, leading to frequent syntax invalidations, incorrect indentation, and broken comment placement in nested constructs.
  When valid: Primitive code generators lacking nested expression structures or indentation scoping.

## Risks

- Node identity key invalidation if syntax nodes are recreated during tree transformation.
  Mitigation: Ensure comment collection operates on immutable syntax trees where node references remain stable throughout formatting.
  Owner: formatting engineering team
- Misplaced comments at complex syntactic boundaries such as multiline expressions or pattern matching blocks.
  Mitigation: Validate placement heuristics against snapshot test suites covering diverse syntax structures.
  Owner: formatting engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct comment visitors to traverse syntax nodes in source order while advancing a peekable comment iterator to match start offsets against node ranges.
- Isolate placement decisions into dedicated placement functions that categorize comments into leading, trailing, or dangling positions relative to enclosing nodes.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution configuration from repository manifests and execute unit tests targeting the comment placement subsystem.
- Discover and run snapshot test validation commands to ensure comment association outputs match accepted snapshots.

Accept when:

- All comment association unit tests and debug snapshot assertions pass with zero failures.
- Source code formatting preserves comments across all syntactic constructs without comment loss or syntax invalidation.

## Enforcement

- Verified by: Automated continuous integration test suites executing comment unit tests and snapshot validations.
- Verified by: Pull request architectural reviews ensuring all comment interactions route through crate::comments rather than modifying node structures.
- Violation handling: Pull requests attempting to embed comment metadata into syntax tree node types or bypassing place_comment will be blocked during review and continuous integration.
- Exception process: Exceptions require approval from formatting subsystem maintainers accompanied by an architectural proposal documenting why external comment association cannot support the specific formatting requirement.
