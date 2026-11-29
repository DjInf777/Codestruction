---
id: spring
name: Spring / Java
area: backend
languages: [java]
case:
  files: "PascalCase"
  packages: "lowercase reverse-domain"
  methods: "camelCase"
  constants: "UPPER_SNAKE"
patterns:
  - "src/main/java/{org}/{capability}/{Thing}.java"
  - "src/test/java/{org}/{capability}/{Thing}Test.java"
example:
  input: "workorders"
  output:
    - "src/main/java/com/acme/workorders/WorkOrderService.java"
    - "src/test/java/com/acme/workorders/WorkOrderServiceTest.java"
---

# Spring / Java

Maven and Gradle layout with one file per public class named after the class.
