# PIPELINE.md - Orchestration Architecture

## Overview

The cyber workspace runs a 1-orchestrator + 7-sub-agent pipeline for research and content automation jobs.

```
                       ┌─────────────────┐
                       │  Orchestrator   │
                       └────────┬────────┘
                                │
        ┌───────────┬───────────┼───────────┬───────────┬────────────┬────────────┐
        ▼           ▼           ▼           ▼           ▼            ▼            ▼
   ┌────────┐  ┌──────────┐ ┌──────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────────┐
   │Scraper │→ │Researcher│→│Transformer│→│ Builder │→│SEO + GEO│→│  Judge  │→│QA + Deploy│
   └────────┘  └──────────┘ └──────────┘ └─────────┘ └─────────┘ └─────────┘ └──────────┘
```

Each stage passes output to the next via a job folder:

```
/jobs/<job_id>/
├── input.json
├── 01_scraper/
├── 02_researcher/
├── 03_transformer/
├── 04_builder/
├── 05_seo_geo/
├── 06_judge/
└── 07_qa_deploy/
```

## Stage contracts

### 1. Scraper
- **Input:** URL list or source spec
- **Output:** Raw HTML/text/JSON per source
- **Failure:** Log to `01_scraper/errors.log`, mark stage failed

### 2. Researcher
- **Input:** Scraper output
- **Output:** Enriched data, notes, citations
- **Failure:** Partial output allowed; flag missing sources

### 3. Transformer
- **Input:** Researcher output
- **Output:** Content in target format (markdown, JSON, etc.)
- **Failure:** Hard fail — content must be valid

### 4. Builder
- **Input:** Transformer output
- **Output:** Assembled page/site assets
- **Failure:** Hard fail — render must succeed

### 5. SEO + GEO
- **Input:** Builder output
- **Output:** Optimized meta, schema, headings, internal links
- **Failure:** Soft warn — judge decides

### 6. Judge
- **Input:** Full chain output
- **Output:** Pass/Fail + quality notes
- **Authority:** Final. Cannot be overridden by other agents.

### 7. QA + Deploy
- **Input:** Judge pass
- **Output:** Published artifacts + deployment receipt
- **Failure:** Rollback protocol

## Job lifecycle

```
queued → running → (review) → done
                  ↘ failed
                  ↘ blocked
```

State transitions written to `state_queue.csv`.

## Schedule

TBD. Proposed default: Mon–Thu 09:00 Mountain Time, file-backed cron.

## Autonomy rules

- Stages 1–5: autonomous
- Stage 6 (Judge): autonomous, but failures hold the job
- Stage 7 (QA + Deploy): **requires human approval** unless explicitly autonomous for the job type

## Open wiring items

- [ ] Real cron schedule and runner
- [ ] Real alert destination (Slack webhook? Email?)
- [ ] Real human reviewer
- [ ] Real deploy target (filesystem path? S3? GitHub Pages?)
- [ ] Real secret store for any external API keys