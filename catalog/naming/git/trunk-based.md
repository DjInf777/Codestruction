---
id: trunk-based
name: Trunk-based
area: git
languages: []
case:
  branches: "short-lived, {slug}"
patterns:
  - "main"
  - "{slug}"
example:
  input: "schedule work orders"
  output:
    - "schedule-work-orders (merged within a day)"
---

# Trunk-based

Everyone merges small changes into main at least daily; unfinished work hides behind flags.
