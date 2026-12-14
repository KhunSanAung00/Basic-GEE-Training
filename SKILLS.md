# Repository Skills

This guide maps practical skills for work in Basic GEE Training. It is repository guidance, not an installable skill package.

## Repository orientation

- Read CLAUDE.md, WAT.md, and README.md before making changes. Check AGENTS.md or existing documentation for more specific instructions.
- Trace the affected workflow from its entry point through related modules, configuration, data, and outputs.
- Reuse existing scripts and conventions; keep changes focused and preserve unrelated user work.

## Domain workflow

- Treat repository documentation and task instructions as the source of truth.
- Confirm inputs, assumptions, units, coordinate systems, dates, schemas, and output destinations relevant to the task.
- Keep credentials and local secrets out of source control; follow the repository ignore and configuration patterns.
- Prefer reproducible, documented processing and deterministic tools for repeated execution.

## Verification and delivery

- Run relevant lightweight checks documented by the repository; distinguish local checks from authenticated or external service execution.
- Review generated outputs and the final diff for correctness, accidental data changes, and sensitive information.
- Update relevant documentation when behavior, parameters, limitations, or operating steps change.
- Summarize files changed, checks performed, and any unverified assumptions.
