---
id: git-flow
name: Git flow
area: git
languages: []
case:
  branches: "fixed prefixes"
patterns:
  - "main"
  - "develop"
  - "feature/{slug}"
  - "release/{version}"
  - "hotfix/{slug}"
example:
  input: "schedule work orders"
  output:
    - "feature/schedule-work-orders"
---

# Git flow

Long-lived main and develop branches with feature, release and hotfix branches. Suits scheduled releases.
