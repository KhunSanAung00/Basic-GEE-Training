# WAT Guide

## Purpose
Beginner Google Earth Engine and remote-sensing course.

## Workflows
- Treat repository documentation and task instructions as the source of truth.
- Define the objective, inputs, steps, outputs, validation, and edge cases before changing code.
- Work primarily in: sessions/ and README.md.
- Preserve existing behavior and user changes unless the task explicitly requires otherwise.

## Agent
1. Read `CLAUDE.md`, the README, and relevant instructions before acting.
2. Inspect existing code and tools; reuse them before adding new ones.
3. Make the smallest coherent change and keep generated/intermediate files out of source control.
4. Run the cheapest relevant validation first, then broader tests when risk warrants it.
5. Report changed files, validation performed, assumptions, and remaining limitations.

## Tools
- Prefer deterministic scripts, modules, tests, and documented commands over manual repetition.
- Keep reusable execution code with the repository's existing tool or script structure.
- Keep secrets in ignored environment/config files; never commit credentials or tokens.
- Confirm before paid API calls, destructive operations, or publishing/deployment.

## Expected Outputs
course lessons, GEE JavaScript examples, and learning documentation.

## Improvement Loop
When work fails: capture the error, identify the cause, fix the smallest responsible component, retest, and update documentation when the lesson is reusable.
