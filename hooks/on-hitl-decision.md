# Hook: on-hitl-decision

## Trigger
Fires when a human reviewer submits a decision for any HITL gate.

## Actions

1. **Validate reviewer authorization** — Check reviewer_id has required role for gate type
2. **Validate decision payload** — Run schema-validation against HITL review response
3. **Log HITL_DECISION** — Write audit entry with reviewer_id, decision, sla_met, time_to_decision
4. **Process decision:**
   - **APPROVE** → store reviewer_id and approval_timestamp, resume workflow to next state
   - **REJECT** → route per gate-specific rejection logic (re-search formula, or fail workflow)
   - **REVISE** → route back to agent with reviewer comments (proposal gate only)
   - **ESCALATE** → re-route to next-level reviewer, reset SLA clock
5. **Update workflow state** — Persist state transition
6. **Cancel SLA timer** — Stop SLA monitoring for this gate

## Failure Behavior
If reviewer not authorized → reject decision, log unauthorized attempt, keep gate open.
If decision payload invalid → reject, return validation errors to reviewer UI.
