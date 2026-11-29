---
id: pep8
name: PEP 8
area: backend
languages: [python]
case:
  files: "snake_case"
  classes: "PascalCase"
  functions: "snake_case"
  constants: "UPPER_SNAKE"
patterns:
  - "{capability}/{thing}.py"
example:
  input: "work_orders"
  output:
    - "work_orders/scheduler.py"
    - "class WorkOrder"
    - "def schedule_visit()"
---

# PEP 8

Python's standard style guide. Short lowercase module names; underscores where they help readability.
