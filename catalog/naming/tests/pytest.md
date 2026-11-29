---
id: pytest
name: pytest
area: tests
languages: [python]
case:
  files: "test_{module}.py"
  functions: "test_{behaviour}"
patterns:
  - "tests/{capability}/test_{thing}.py"
example:
  input: "work order scheduler"
  output:
    - "tests/work_orders/test_scheduler.py"
    - "def test_rejects_past_dates()"
---

# pytest

pytest discovers test_*.py files and test_* functions.
