# Hook: on-workflow-start

## Trigger
Fires when a new workflow session is created (state = `INITIATED`).

## Actions

1. **Generate workflow_id** — Format: `wf_{YYYYMMDD}_{sequence}`
2. **Initialize workflow state** — Create state object with all accumulated_outputs set to null
3. **Log WORKFLOW_INITIATED** — Write audit entry via audit-logger
4. **Validate source payload** — Check raw_brief_payload is present and non-empty
5. **Check submission_type** — Confirm `sub_50k` type; reject others immediately
6. **Record initiator** — Store `initiated_by` from SAP CX webhook payload
7. **Start workflow timer** — Record `created_at` for 72-hour max duration enforcement

## Failure Behavior
If any initialization step fails → do not proceed to BRIEF_INGESTION. Return error to source system.
