# QA + Deploy

Stage 7. Final verification and publishing.

## Responsibilities

- Re-verify Judge output
- Run final smoke tests
- Deploy to target (filesystem, S3, GitHub Pages, etc.)
- Roll back on failure
- Emit deployment receipt

## Inputs

- Judge pass + full `/jobs/<job_id>/` tree

## Outputs

- Deployed artifacts
- `/jobs/<job_id>/07_qa_deploy/receipt.json`

## Stage

7 — requires human approval unless explicitly autonomous for the job type.