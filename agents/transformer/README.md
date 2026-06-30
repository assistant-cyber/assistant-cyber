# Transformer

Stage 3. Reshapes researcher output into the target format.

## Responsibilities

- Take researcher output
- Reshape into target format (markdown article, JSON payload, structured doc, etc.)
- Validate against format spec
- Hard fail on invalid output

## Inputs

- `/jobs/<job_id>/02_researcher/output.json`

## Outputs

- `/jobs/<job_id>/03_transformer/output.md` (or `.json`)

## Stage

3