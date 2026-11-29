---
id: layered
name: Layered
area: folder-map
languages: []
tree:
  - "api/"
  - "services/"
  - "models/"
  - "schemas/"
  - "tests/"
example:
  input: work_orders
  output:
    - "api/work_orders.py"
    - "services/work_orders.py"
    - "models/work_orders.py"
    - "schemas/work_orders.py"
    - "tests/api/test_work_orders.py"
---

# Layered

Folders by technical layer, every capability spread across them. Simple for small apps. Conflicts with the structure principle that a folder is a boundary, not a bucket, so larger repos record it as a departure or choose another map.
