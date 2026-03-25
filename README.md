# Universal Claude Code Template

A reusable Claude Code configuration template with:
- core stack-agnostic rules,
- reusable role-based agents,
- profile-based stack overlays.

## Repository model

- **Core**: `.claude/agents`, `.claude/rules`, `.claude/skills`
- **Profiles**: `.claude/profiles/<profile-name>/...`

This keeps baseline behavior universal while allowing practical stack defaults.

## Included profiles

### 1) `node-ts-vue2-electron` (recommended default)
Optimized examples and commands for:
- Node.js 20+
- TypeScript
- Vue 2
- Electron

### 2) `laravel` (legacy optional)
Previous project-specific Laravel/Inertia/Vue setup preserved as an isolated profile.
Use only when needed.

## Quick start

1. Copy `.claude/` and `CLAUDE.md` into your project.
2. Start with core rules.
3. Enable or adapt a profile from `.claude/profiles/`.
4. Customize commands and tools for your project runtime.

## How to enable a profile

See `docs/customization.md`.

## Core vs profile decision rule

- If guidance works across stacks, keep it in core.
- If guidance depends on framework/runtime/tooling details, move it to a profile.

## Project goals

- Keep core guidance universal.
- Preserve Claude Code compatibility.
- Isolate stack assumptions.
- Keep workflows practical and production-minded.
