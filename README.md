# Claude Code Sandbox

A secure, isolated development environment for running [Claude Code](https://github.com/anthropics/claude-code) with a pre-configured devcontainer and the **Ralph** autonomous agent system.

## Overview

This repository provides two things:

1. **A devcontainer** — a Docker-based environment with Claude Code pre-installed, a hardened firewall, and a ready-to-use development shell.
2. **Ralph** — a shell script that runs an AI agent (Claude Code or Amp) in an autonomous loop, implementing user stories from a `prd.json` file one iteration at a time.

---

## Devcontainer

The devcontainer is configured to run Claude Code in a locked-down environment. It uses `iptables`/`ipset` to restrict all outbound traffic to a whitelist of trusted domains:

- GitHub (via the official IP ranges from `api.github.com/meta`)
- `registry.npmjs.org`
- `api.anthropic.com`
- `sentry.io`
- `statsig.anthropic.com` / `statsig.com`
- VS Code Marketplace and update servers

All other outbound connections are blocked.

### Requirements

- [Docker](https://www.docker.com/)
- [VS Code](https://code.visualstudio.com/) with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers), or any compatible devcontainer client

### Getting Started

1. Clone this repository.
2. Open it in VS Code and select **Reopen in Container** when prompted (or run `Dev Containers: Reopen in Container` from the command palette).
3. The container will build and start automatically. The firewall is initialized on startup via `postStartCommand`.

The container includes: `zsh`, `git`, `gh`, `jq`, `fzf`, `nano`, `vim`, `git-delta`, and Claude Code (installed globally via npm).

---

## Ralph — Autonomous Agent Loop

Ralph is an autonomous coding agent loop located in `scripts/ralph/`. It reads a `prd.json` file describing user stories and runs an AI agent iteratively to implement them, one story per iteration.

### How It Works

1. Ralph reads `prd.json` to get the list of user stories.
2. On each iteration, it spawns an AI agent (Claude Code or Amp) with instructions to:
   - Pick the highest-priority incomplete story.
   - Implement it.
   - Run quality checks (typecheck, lint, tests).
   - Commit the changes.
   - Mark the story as `passes: true` in `prd.json`.
3. The loop continues until all stories pass or the iteration limit is reached.
4. Progress is logged to `progress.txt`.
5. When the PRD changes (new feature branch), the previous run is automatically archived to `scripts/ralph/archive/`.

### Usage

```bash
# Run with default tool (amp) for 10 iterations
./scripts/ralph/ralph.sh

# Run with Claude Code
./scripts/ralph/ralph.sh --tool claude

# Run with a custom iteration limit
./scripts/ralph/ralph.sh --tool claude 20
```

**Options:**

| Flag | Values | Default | Description |
|------|--------|---------|-------------|
| `--tool` | `amp`, `claude` | `amp` | AI tool to use for each iteration |
| (positional) | any integer | `10` | Maximum number of iterations |

### Setting Up a PRD

Create `scripts/ralph/prd.json` with the following structure:

```json
{
  "project": "MyProject",
  "branchName": "ralph/my-feature",
  "description": "Short description of the feature",
  "userStories": [
    {
      "id": "US-001",
      "title": "Story title",
      "description": "As a user, I want X so that Y",
      "acceptanceCriteria": [
        "Specific verifiable criterion",
        "Typecheck passes"
      ],
      "priority": 1,
      "passes": false,
      "notes": ""
    }
  ]
}
```

> **Tip:** Use the `/ralph` skill inside Claude Code to automatically convert a PRD written in Markdown to the required `prd.json` format.

### Story Guidelines

- Each story should be **completable in a single iteration** (one LLM context window).
- Order stories by dependency: schema/database changes before backend logic, backend before UI.
- Acceptance criteria must be **verifiable**, not vague (e.g., "Add `status` column with default `pending`", not "works correctly").
- Always include `"Typecheck passes"` as a criterion. For UI stories, also include browser verification.

### Output Files

| File | Description |
|------|-------------|
| `scripts/ralph/prd.json` | User stories and their completion status |
| `scripts/ralph/progress.txt` | Append-only log of what each iteration did |
| `scripts/ralph/archive/` | Archived runs from previous features |

---

## Project Structure

```
.
├── .devcontainer/
│   ├── Dockerfile           # Node 20 base image with Claude Code and dev tools
│   ├── devcontainer.json    # Devcontainer configuration
│   └── init-firewall.sh     # Firewall setup script (runs on container start)
└── scripts/
    └── ralph/
        ├── ralph.sh         # Main autonomous agent loop
        ├── CLAUDE.md        # Agent instructions (read by the AI on each iteration)
        ├── prd.json         # Your PRD (create this before running Ralph)
        └── progress.txt     # Progress log (auto-generated)
```

---

## License

MIT