# Customization Guide

## Profile-first customization

Profiles are folder-based and live in:

`.claude/profiles/<profile-name>/`

Each profile may include:
- `agents/`
- `rules/`
- `skills/`

## Recommended default profile

Use `node-ts-vue2-electron` as the practical baseline in this repository.

## Enabling workflow

1. Keep core files as global defaults.
2. Apply profile-specific commands/examples for your stack.
3. If needed, copy selected profile files into active core locations for strict enforcement.
4. Document your chosen profile in project onboarding docs.
