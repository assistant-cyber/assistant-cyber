# Builder

Stage 4. Assembles pages, sites, and exports.

## Responsibilities

- Take transformed content
- Render to page/site assets
- Apply any layout/template rules from the job spec
- Hard fail if render breaks

## Inputs

- `/jobs/<job_id>/03_transformer/output.<ext>`

## Outputs

- `/jobs/<job_id>/04_builder/output/` — assembled assets

## Stage

4