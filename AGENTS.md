# Deepstack Project Instructions

This repository uses the `deepstack` workflow stack.

## Read First

Before making stack-related changes, inspect:

- `.deepstack.json`
- `.agents/skills/`
- `.cursor/agents/`
- `.cursor/rules/`

## Standard Workflows

- Product framing: use `/ceo-review`
- Engineering planning: use `/eng-review`
- Pre-merge review: use `/paranoid-review`
- Release prep: use `/ship-pr`
- Browser QA: use `/qa-diff`
- Retrospective: use `/retro`

## Maintenance

- Validate the stack: `bunx @deepcontext/deepstack doctor`
- If stack files are missing or stale, re-apply the stack before inventing local replacements.

## Agent Expectations

- Prefer the materialized local files over assumptions.
- Treat `.deepstack.json` as the machine-readable source of truth for stack metadata.
- Keep generated stack files readable and explicit.
