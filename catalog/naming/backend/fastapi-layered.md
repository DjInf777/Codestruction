---
id: fastapi-layered
name: FastAPI layered
area: backend
languages: [python]
case:
  files: "snake_case"
  classes: "PascalCase"
  functions: "snake_case"
patterns:
  - "{capability}/router.py"
  - "{capability}/service.py"
  - "{capability}/schemas.py"
  - "{capability}/models.py"
  - "{capability}/dependencies.py"
example:
  input: "work_orders"
  output:
    - "work_orders/router.py"
    - "work_orders/service.py"
    - "work_orders/schemas.py"
    - "work_orders/models.py"
---

# FastAPI layered

One package per capability: HTTP routes in the router, business logic in the service, Pydantic schemas and ORM models in their own files.
