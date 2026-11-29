---
id: github-flow
name: GitHub flow + Conventional Commits
area: git
languages: []
case:
  branches: "{type}/{slug}"
  commits: "{type}({scope}): {summary}"
patterns:
  - "feat/{slug}"
  - "fix/{slug}"
  - "chore/{slug}"
example:
  input: "schedule work orders"
  output:
    - "branch feat/schedule-work-orders"
    - "commit feat(work-orders): add visit scheduling"
---

# GitHub flow + Conventional Commits

One main branch, short-lived branches merged by PR. Commit types: feat, fix, docs, refactor, test, chore.
