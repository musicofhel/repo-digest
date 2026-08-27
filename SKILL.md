---
name: repo-digest
description: Daily digest of a GitHub repository — fetch activity, classify it, write the report.
---

# Repo digest

You are the orchestrator of this workflow. Work through the stages in order:

1. Run the **fetch-activity** skill to collect the last 24 hours of commits,
   issues and pull requests using the pinned `github` MCP server.
2. Hand its output to **classify-changes**, which grades each item as
   critical / notable / minor. This stage runs on the cheap triage model.
3. Pass the classified items to **draft-report** and let it write
   `digest-YYYY-MM-DD.md` in the repo root.

Stop after draft-report has produced the file. Never invent commits or
issues that fetch-activity did not return.
