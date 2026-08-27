---
name: fetch-activity
description: Pull the last 24h of commits, issues and PRs from the target GitHub repository.
metadata:
  workflow:
    after: []
    model: default
---

# Fetch activity

Use the `github` MCP server (pinned in workflow.lock.yaml) to list, for the
repository named in `$REPO`:

- commits since 24h ago (sha, author, message),
- issues opened or updated in that window,
- pull requests opened, merged or updated in that window.

Return the raw lists as structured markdown. If GITHUB_TOKEN is missing,
say so and stop instead of guessing.
