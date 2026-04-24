# Hook: on-workflow-complete

## Trigger
Fires when a workflow reaches a terminal state (COMPLETED, FAILED, or BRIEF_REJECTED).

## Actions

1. **Log terminal event:**
   - COMPLETED → log WORKFLOW_COMPLETED with final proposal URL
   - FAILED → log WORKFLOW_FAILED with failure reason and error history
   - BRIEF_REJECTED → log WORKFLOW_FAILED with rejection reason
2. **Finalize audit trail** — Write closing audit entry with full workflow summary
3. **Calculate workflow metrics:**
   - Total duration (created_at → now)
   - Steps completed
   - HITL gates triggered and time spent in review
   - Errors and retries encountered
4. **Emit metrics** — Push to Azure Monitor for dashboard and alerting
5. **Archive workflow state** — Move to cold storage for long-term retention
6. **Notify initiator:**
   - COMPLETED → notification with proposal URL and approval details
   - FAILED → notification with failure reason and next steps
   - BRIEF_REJECTED → notification with rejection reason and missing fields

## For COMPLETED workflows only:
- Remove DRAFT watermark from proposal document
- Generate final proposal document URL
- Update SAP CX opportunity status to `Proposal Generated`
