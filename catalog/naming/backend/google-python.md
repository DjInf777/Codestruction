---
id: google-python
name: Google Python style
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
    - "_internal_helper() for module-private names"
---

# Google Python style

Google's Python guide. Builds on PEP 8 with stricter rules on imports, docstrings and a leading underscore for internal names.
