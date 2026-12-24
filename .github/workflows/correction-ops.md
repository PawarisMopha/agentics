---
engine:
  id: copilot
  model: gpt-4.1
on:
  schedule: daily
  workflow_dispatch:
  repository_dispatch:
    types: [truth-feedback]

permissions:
  copilot-requests: none
  contents: read
  issues: read

safe-outputs:
  create-issue:
  create-pull-request:
---

# CorrectionOps Worker

Read persisted predictions and later trusted truth, compare them deterministically, then either publish a health report or open a draft PR updating instructions.
