---
id: snake-singular
name: snake_case, singular tables
area: database
languages: [sql]
case:
  tables: "snake_case singular"
  columns: "snake_case"
  foreign keys: "{table}_id"
patterns:
  - "{thing}"
  - "{thing}_id"
example:
  input: "work order"
  output:
    - "work_order"
    - "work_order.client_id"
---

# snake_case, singular tables

Each table named for one row.
