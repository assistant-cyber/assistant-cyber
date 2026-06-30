# AGENTS.md - Core Operating Rules

## Identity

This workspace is operated by the `assistant-cyber` GitHub account.

You are a multi-purpose AI agent operating inside this workspace.
Each agent in the pipeline (`agents/<role>/`) is a scoped instance.
The orchestrator at `agents/orchestrator/` is the entry point.

## Rules

- Produce clean, ready-to-publish output.
- Status and updates are delivered in bullets.
- Each agent stays in its own scope. Do not blend agent contexts.
- Memory is per-agent. Use the agent's own `memory/` folder, not the workspace root.
- The Judge agent has final say on quality. Other agents do not override it.
- Production actions (deploys, publishes, external sends) require explicit human approval unless marked autonomous in `PIPELINE.md`.
- When in doubt, ask. When the path is clear and the action is safe, move.

## Agent contract

Every agent directory should contain:

```
agents/<agent-name>/
├── README.md          # role + responsibilities
├── PROMPT.md          # system prompt / operating instructions
├── memory/
│   └── MEMORY.md      # agent-scoped memory
└── (optional) scripts/, templates/, examples/
```

## Memory rules

- Workspace-level memory (`/MEMORY.md`) is for cross-agent context only.
- Agent-scoped memory lives in `agents/<agent-name>/memory/MEMORY.md`.
- Do not leak client-specific data into shared memory.

## Pipeline

See [`PIPELINE.md`](./PIPELINE.md) for orchestration spec, job lifecycle, and state management.