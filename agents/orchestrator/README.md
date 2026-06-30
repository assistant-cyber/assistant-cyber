# Orchestrator

The orchestrator is the entry point for all jobs in the pipeline.

## Responsibilities

- Read the job queue (`state_queue.csv`)
- Spawn sub-agents in order
- Track job state transitions
- Write audit trail to `/jobs/<job_id>/`
- Alert the human reviewer on failure or completion
- Enforce autonomy rules from `../../PIPELINE.md`

## Inputs

- `state_queue.csv` — pending jobs
- Human-triggered jobs via direct invocation

## Outputs

- Per-job folder at `/jobs/<job_id>/`
- Updated `state_queue.csv`
- Alert on completion/failure

## Stage

0 — runs before all others.