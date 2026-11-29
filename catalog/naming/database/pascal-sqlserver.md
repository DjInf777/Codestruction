---
id: pascal-sqlserver
name: PascalCase (SQL Server)
area: database
languages: [sql]
case:
  tables: "PascalCase plural"
  columns: "PascalCase"
  foreign keys: "{Thing}Id"
patterns:
  - "{Things}"
  - "{Thing}Id"
example:
  input: "work order"
  output:
    - "WorkOrders"
    - "WorkOrders.ClientId"
    - "CreatedAt"
---

# PascalCase (SQL Server)

Common in Microsoft SQL Server and .NET shops.
