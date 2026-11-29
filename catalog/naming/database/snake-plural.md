---
id: snake-plural
name: snake_case, plural tables
area: database
languages: [sql]
case:
  tables: "snake_case plural"
  columns: "snake_case"
  foreign keys: "{singular}_id"
patterns:
  - "{things}"
  - "{thing}_id"
example:
  input: "work order"
  output:
    - "work_orders"
    - "work_orders.client_id"
    - "created_at"
---

# snake_case, plural tables

The most common PostgreSQL convention.
