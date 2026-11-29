---
id: mirror-tree
name: Mirror source tree
area: tests
languages: []
case:
  files: "same name as source, test prefix or suffix per language"
patterns:
  - "tests/{same path as source}"
example:
  input: "work_orders/scheduler.py"
  output:
    - "tests/work_orders/test_scheduler.py"
---

# Mirror source tree

tests/ mirrors the source tree folder for folder. Matches the structure principles.
