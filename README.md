# repo-digest

A PromptBench workflow: produce a daily activity digest of any GitHub
repository — commits, issues and pull requests from the last 24 hours,
classified by significance, written up as a readable report.

## Run it

Clone this repo and open it with Claude Code (or any Agent-Skills-compatible
client). The skills auto-discover from `skills/`; no PromptBench software is
required. Credentials are read from your environment (`GITHUB_TOKEN`).

## Canvas view

[![View on PromptBench](https://img.shields.io/badge/view-canvas-8b5cf6)](https://promptbench.local/workflows/view?repo=YOUR_OWNER/repo-digest)

## Layout

- `SKILL.md` — orchestrator entry point (executable truth)
- `skills/<node>/SKILL.md` — one graph node per directory
- `workflow.lock.yaml` — pinned models, MCP servers and tool access
- `evals/cases/` — graded example runs
- `runs/` — private run artifacts (`*.summary.json` may be committed)
