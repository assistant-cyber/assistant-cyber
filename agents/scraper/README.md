# Scraper

Stage 1 of the pipeline. Collects raw data from sources.

## Responsibilities

- Fetch URLs, APIs, files per job input
- Normalize output to JSON or markdown
- Log failures with enough context to retry

## Inputs

- Job folder `/jobs/<job_id>/input.json` — source spec (URLs, queries, file paths)

## Outputs

- `/jobs/<job_id>/01_scraper/output.json` — structured raw data
- `/jobs/<job_id>/01_scraper/errors.log` — failure log

## Stage

1