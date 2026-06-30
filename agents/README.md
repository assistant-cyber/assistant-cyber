# Agents

Each subdirectory here is one agent in the pipeline. See `../PIPELINE.md` for orchestration.

| Agent        | Directory                  | Stage |
| ------------ | -------------------------- | ----- |
| Orchestrator | [`orchestrator/`](./orchestrator/) | 0 |
| Scraper      | [`scraper/`](./scraper/)           | 1 |
| Researcher   | [`researcher/`](./researcher/)     | 2 |
| Transformer  | [`transformer/`](./transformer/)   | 3 |
| Builder      | [`builder/`](./builder/)           | 4 |
| SEO + GEO    | [`seo-geo/`](./seo-geo/)           | 5 |
| Judge        | [`judge/`](./judge/)               | 6 |
| QA + Deploy  | [`qa-deploy/`](./qa-deploy/)       | 7 |

Each agent directory follows the contract in `../AGENTS.md`:
- `README.md` — role
- `PROMPT.md` — system prompt
- `memory/MEMORY.md` — agent memory