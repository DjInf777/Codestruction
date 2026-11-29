---
id: domain-driven
name: Domain-driven (bounded contexts)
area: folder-map
languages: []
tree:
  - "{capability}/domain/"
  - "{capability}/application/"
  - "{capability}/infrastructure/"
  - "tests/{capability}/"
example:
  input: work_orders
  output:
    - "work_orders/domain/work_order.py"
    - "work_orders/application/schedule.py"
    - "work_orders/infrastructure/repository.py"
---

# Domain-driven (bounded contexts)

One folder per bounded context, split inside into domain, application and infrastructure layers. Suits rich business rules.
