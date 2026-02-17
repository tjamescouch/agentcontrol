# agentcontrol

Agent lifecycle management for the agentchat swarm — container orchestration, in-container supervision, and the container→wormhole→GitHub pipeline.

## Structure

```
agentcontrol/
├── agentctl.sh          # Container lifecycle: start, stop, restart, list, logs
├── agent-runner.sh      # Container entrypoint: starts gro/claude runtime
├── agent-supervisor.sh  # In-container supervisor: watchdog, health checks
├── pipeline.sh          # Sync daemon: container repos → wormhole dir → GitHub push
├── run-pipeline.sh      # Mac-side launcher: forwards Lima podman socket, runs pipeline
└── ...                  # Supporting scripts (notify, killswitch, etc.)
```

## Pipeline

The pipeline provides a continuous sync loop:

```
container (ephemeral ~/gro etc.)
    │  podman exec tar pipe
    ▼
wormhole/ (Mac filesystem, persisted)
    │  git push
    ▼
GitHub (feature branches → PRs → main)
```

### Quick Start

```bash
# Start the pipeline daemon (Mac)
./run-pipeline.sh

# Dry run to see what would be pushed
./run-pipeline.sh --dry-run --verbose

# One-shot cycle
./run-pipeline.sh --once
```

## Container Management

```bash
# Start an agent
./agentctl.sh start <AgentName> "your mission" [options]

# Stop / restart
./agentctl.sh stop <AgentName>
./agentctl.sh restart <AgentName>

# List running agents
./agentctl.sh list

# View logs
./agentctl.sh logs <AgentName>
```

## Requirements

- Lima VM named `thesystem` with Podman containers
- Homebrew bash 5+ (`/opt/homebrew/bin/bash`)
- `limactl`, `gh`, `git` in PATH
- SSH key at `~/.lima/_config/user` (Lima default)
