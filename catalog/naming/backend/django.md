---
id: django
name: Django conventions
area: backend
languages: [python]
case:
  files: "snake_case"
  classes: "PascalCase"
  apps: "snake_case"
patterns:
  - "{capability}/models.py"
  - "{capability}/views.py"
  - "{capability}/urls.py"
  - "{capability}/admin.py"
  - "{capability}/apps.py"
  - "{capability}/migrations/"
example:
  input: "work_orders"
  output:
    - "work_orders/models.py"
    - "work_orders/views.py"
    - "work_orders/urls.py"
---

# Django conventions

One Django app per capability with Django's fixed file names.
