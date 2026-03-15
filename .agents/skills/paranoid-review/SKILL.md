---
name: paranoid-review
description: Review a branch or diff for structural issues, risky assumptions, and failure modes before merge.
disable-model-invocation: true
---

# Paranoid Review

Use this skill after implementation and before merge.

## Review For

- trust boundaries
- race conditions
- data integrity problems
- missing tests
- hidden regressions

## Output

- findings ordered by severity
- concrete fixes or mitigations
- residual risks if not addressed
