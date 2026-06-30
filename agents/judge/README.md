# Judge

Stage 6. Final quality gate. Cannot be overridden by other agents.

## Responsibilities

- Review the full pipeline output
- Run category-based quality checks
- Pass or fail the job
- Return detailed notes

## Inputs

- Full `/jobs/<job_id>/` tree

## Outputs

- `/jobs/<job_id>/06_judge/verdict.json` — pass/fail + notes

## Stage

6 — final authority on quality.