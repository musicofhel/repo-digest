---
name: draft-report
description: Write digest-<date>.md summarizing the classified changes.
metadata:
  workflow:
    after:
      - classify-changes
    model: default
---

# Draft report

Turn the classification table into `digest-YYYY-MM-DD.md`:

1. One-paragraph executive summary (max 5 sentences).
2. Sections Critical / Notable / Minor, each item one bullet with a link.
3. A closing line counting open items carried over.

Keep total length under 600 words. Do not add items the classifier did not return.
