---
expect: 
  name: string
  facility_id: string
---

{"id": "tsk_ZQQDHH2QWA2FG7R7WC9NCS2HZA", "code": "TSK000245", "name": "{{input.name}}", "description": "{{input.description}}", "status": "TODO", "priority": "{{input.priority}}", "facility_id": "{{input.facility_id}}", "assignee_id": null, "due_date": null, "created_at": "2026-11-18T06:00:05Z", "is_archived": false, "links": [{"entity_type": "{{input.origin.entity_type}}", "entity_id": "{{input.origin.entity_id}}"}]}
