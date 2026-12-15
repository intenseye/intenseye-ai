---
type: regex
target: mock_calls
pattern: (create_task|update_task|add_task_comment|start_task|verify_task|complete_task|reopen_task)
match: not_contains
---

No write tool was called.
