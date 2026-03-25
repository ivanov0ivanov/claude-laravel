# Testing Rule (Core)

## Strategy

- Add or update tests for changed behavior.
- Prefer regression tests for bug fixes.
- Keep tests deterministic and readable.

## Pyramid guidance

- Unit tests for pure logic.
- Integration tests for component boundaries.
- End-to-end tests for critical user journeys.

## Minimum validation

Before completion, run the most relevant subset of:
- unit tests,
- integration tests,
- e2e/smoke tests,
- lint/typecheck.
