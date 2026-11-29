---
id: hexagonal
name: Hexagonal (ports and adapters)
area: folder-map
languages: []
tree:
  - "{capability}/domain/"
  - "{capability}/ports/"
  - "{capability}/adapters/inbound/"
  - "{capability}/adapters/outbound/"
example:
  input: work_orders
  output:
    - "work_orders/domain/work_order.py"
    - "work_orders/ports/repository.py"
    - "work_orders/adapters/inbound/http.py"
    - "work_orders/adapters/outbound/postgres.py"
---

# Hexagonal (ports and adapters)

Business logic in the centre, talking to the outside only through ports. Adapters can be swapped without touching the domain.
