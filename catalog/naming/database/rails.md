---
id: rails
name: Rails / ActiveRecord
area: database
languages: [sql, ruby]
case:
  tables: "snake_case plural"
  models: "PascalCase singular"
  foreign keys: "{model}_id"
  timestamps: "created_at, updated_at"
patterns:
  - "{things}"
  - "{thing}_id"
example:
  input: "work order"
  output:
    - "table work_orders"
    - "model WorkOrder"
    - "work_orders.client_id"
---

# Rails / ActiveRecord

ActiveRecord's conventions, used by many ORMs.
