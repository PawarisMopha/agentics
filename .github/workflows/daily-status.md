---
on:
  workflow_dispatch:
  schedule: daily
permissions:
  contents: read
  issues: read
  pull-requests: read
  copilot-requests: write
engine: gemini
tools:
  github:
    toolsets: [issues, pull_requests]
safe-outputs:
  threat-detection: false
  create-issue:
    title-prefix: "[status] "
---

# Daily repository status

Summarize open issues and recent pull request activity in one concise issue.
