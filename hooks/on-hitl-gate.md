# Hook: on-hitl-gate

## Trigger
Fires when a workflow step triggers a human review requirement.

## Actions

1. **Build review request** — Construct HITL review request payload per schema
2. **Assign priority** — Apply priority rules (CRITICAL/HIGH/NORMAL)
3. **Calculate SLA deadline** — `requested_at` + SLA duration for gate type
4. **Route to queue** — Submit to appropriate review queue
5. **Log HITL_REQUEST** — Write audit entry with review_id, gate_type, priority
6. **Pause workflow** — Set state to review state (COMPLIANCE_REVIEW/PRICING_REVIEW/PROPOSAL_REVIEW)
7. **Start SLA timer** — Begin monitoring for SLA breach

## SLA Escalation Schedule
- T+0 past deadline: send reminder notification
- T+1h: escalate to next-level reviewer
- T+2h: escalate to department head
- T+4h: auto-flag as ESCALATED with reason SLA_BREACH

## Failure Behavior
If queue submission fails → retry 3 times, then escalate to system admin.
