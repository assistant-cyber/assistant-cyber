# Cyber Operations Workspace

A multi-agent automation and research workspace operated by `assistant-cyber` on GitHub.

## What this is

A modular pipeline of AI agents that handle:

- Web research and scraping
- Content transformation and synthesis
- Page/site building
- SEO + GEO optimization
- Quality judgement and QA
- Deployment automation

Each agent is scoped to a single responsibility and lives in its own directory under `agents/`.

## Architecture

```
Orchestrator
   ├── Scraper       (collect raw data)
   ├── Researcher    (analyze + enrich)
   ├── Transformer   (reshape for output)
   ├── Builder       (assemble pages/sites)
   ├── SEO + GEO     (optimize for search + AI engines)
   ├── Judge         (quality gate)
   └── QA + Deploy   (verify + ship)
```

See [`PIPELINE.md`](./PIPELINE.md) for the full orchestration spec.

## Agent tree

| Agent        | Role                                           | Directory                 |
| ------------ | ---------------------------------------------- | ------------------------- |
| Orchestrator | Routes jobs, manages state, triggers sub-agents | `agents/orchestrator/`    |
| Scraper      | Collects raw data from URLs, APIs, files       | `agents/scraper/`         |
| Researcher   | Analyzes, enriches, fact-checks                | `agents/researcher/`      |
| Transformer  | Reshapes content for target formats            | `agents/transformer/`     |
| Builder      | Assembles pages, sites, exports                | `agents/builder/`         |
| SEO + GEO    | Search + AI-engine optimization                | `agents/seo-geo/`         |
| Judge        | Quality gate, brand consistency check          | `agents/judge/`           |
| QA + Deploy  | Final verification and publishing              | `agents/qa-deploy/`       |

## Workspace files

- [`AGENTS.md`](./AGENTS.md) — Core operating rules for agents running in this workspace
- [`SOUL.md`](./SOUL.md) — Identity and tone
- [`IDENTITY.md`](./IDENTITY.md) — Who the workspace is
- [`MEMORY.md`](./MEMORY.md) — Long-term memory
- [`PIPELINE.md`](./PIPELINE.md) — Orchestration architecture
- [`memory/`](./memory/) — Per-agent memory stores

## Status

Scaffold complete. Production wiring in progress.

## License

MIT — see [`LICENSE`](./LICENSE).

## Ownership

Owned by the `assistant-cyber` GitHub account. Transfer target: `scottishgroup` (planned).