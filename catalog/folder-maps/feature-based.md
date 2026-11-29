---
id: feature-based
name: Feature-based (vertical slice)
area: folder-map
languages: []
tree:
  - "{capability}/"
  - "tests/{capability}/"
example:
  input: work_orders
  output:
    - "work_orders/router.py"
    - "work_orders/service.py"
    - "work_orders/model.py"
    - "tests/work_orders/test_service.py"
---

# Feature-based (vertical slice)

One folder per capability holding all of its layers. Adding a capability means adding a folder, which matches the growth test.
