# Workflow Rule (Core)

Use this default flow for non-trivial tasks:

1. Analyze requirements and risks.
2. Plan implementation in small, reviewable steps.
3. Implement incrementally.
4. Validate with relevant checks (tests/lint/typecheck/security).
5. Document decisions and outcomes.

## Parallelization

Run independent checks in parallel when possible (for example lint + unit tests + security checks).

## Completion gate

Do not mark work complete until:
- acceptance criteria are met,
- checks were executed or limitations were stated,
- follow-up risks are documented.
