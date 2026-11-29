---
id: clean-architecture
name: Clean architecture
area: folder-map
languages: []
tree:
  - "{capability}/entities/"
  - "{capability}/use_cases/"
  - "{capability}/interface_adapters/"
  - "frameworks/"
example:
  input: work_orders
  output:
    - "work_orders/entities/work_order.py"
    - "work_orders/use_cases/schedule_work_order.py"
    - "work_orders/interface_adapters/controller.py"
---

# Clean architecture

Concentric layers where dependencies point inward only: entities, use cases, interface adapters, frameworks.
