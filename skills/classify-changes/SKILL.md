---
name: classify-changes
description: Grade every fetched item as critical / notable / minor.
metadata:
  workflow:
    after:
      - fetch-activity
    mode: inline
    model: cheap-triage
---

# Classify changes

Read the fetched activity list and assign exactly one grade per item:

- **critical** — breaking change, security fix, regression, or a PR targeting a release branch
- **notable** — new feature, dependency bump with changelog entry, accepted RFC issue
- **minor** — docs, typos, CI tweaks, bot chores

Emit a markdown table: grade | kind | title | link. Discard nothing;
silence is a bug. Your output feeds draft-report verbatim.
