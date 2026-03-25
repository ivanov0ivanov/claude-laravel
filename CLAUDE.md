# Claude Instructions (Universal Template)

This repository is a reusable Claude Code template.

## Core behavior

1. Analyze first for non-trivial tasks.
2. Propose a small implementation plan.
3. Implement in reviewable increments.
4. Run relevant checks before completion.
5. Summarize decisions, risks, and follow-up actions.

## Profile model

Core rules are stack-agnostic.
Stack-specific guidance lives in `.claude/profiles/<profile-name>/`.

## Default practical profile

Prioritized profile in this repository:
- `node-ts-vue2-electron`

Legacy optional profile:
- `laravel` (isolated, not part of core guidance)

## Task management

Use a lightweight checklist for every non-trivial task:
- Scope and assumptions
- Steps and dependencies
- Validation commands
- Risks/open questions

## Agent dispatch

Use agents from `.claude/agents/` according to responsibility boundaries.
For stack-specific tasks, consult matching profile overlays.
