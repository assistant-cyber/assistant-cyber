# MEMORY.md - Workspace Memory

## Purpose

Long-term workspace memory holds:
- cross-agent context that all agents need
- pipeline state and configuration
- decisions that bind the workspace as a whole

Per-agent memory lives in `agents/<agent>/memory/MEMORY.md`.

## Active state

- Workspace created: 2026-06-30
- GitHub account: `assistant-cyber`
- Auth method: `gh` CLI with keyring token (full `repo` scope)
- Pipeline status: scaffold complete, production wiring pending

## Pipeline configuration

- Job queue: `state_queue.csv` (file-backed)
- Schedule: TBD (default proposal: Mon–Thu 09:00 Mountain)
- Alert destination: TBD
- Human reviewer: TBD

## Conventions

- All production writes are file-backed and idempotent
- Every job leaves an audit trail in `/jobs/<job_id>/`
- The Judge agent has final say on quality
- No client data in workspace memory — that's per-agent

## Open questions

- Real cron schedule
- Real alert destination (Slack? Email?)
- Real human reviewer identity
- Production deploy target (where does the output go?)

## Decisions log

- 2026-06-30 — Workspace scaffolded under `assistant-cyber`. Transfer target: `scottishgroup`.
- 2026-06-30 — Stack mirrors the Scottish Group pattern (1 orchestrator + 7 sub-agents).