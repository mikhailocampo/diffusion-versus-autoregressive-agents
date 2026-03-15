---
name: ship-pr
description: Prepare a branch for review or merge by running checks, summarizing changes, and handling release hygiene.
disable-model-invocation: true
---

# Ship PR

Use this skill for final-mile release hygiene on a ready branch.

## Focus

- confirm branch state
- run relevant checks
- summarize changes
- prepare PR-ready output

## Rules

- do not invent release steps the repo does not use
- stop and report when required checks fail
- prefer explicit evidence over generic claims
