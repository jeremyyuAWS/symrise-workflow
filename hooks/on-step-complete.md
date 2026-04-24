# Hook: on-step-complete

## Trigger
Fires after every specialist agent returns a validated response.

## Actions

1. **Validate response schema** — Run schema-validation skill against agent output
2. **Store output** — Write agent output to `accumulated_outputs[step_name]`
3. **Log AGENT_RESPONSE** — Write audit entry with output_payload_hash and latency_ms
4. **Log STATE_TRANSITION** — Write audit entry for the transition from current to next state
5. **Evaluate HITL triggers** — Check if the output requires a human review gate
6. **Update workflow state** — Persist new state before proceeding to next step
7. **Check workflow duration** — If elapsed > 72 hours → auto-escalate

## Failure Behavior
If schema validation fails → do not store output, log SCHEMA_VALIDATION error, transition to FAILED.
If audit write fails → halt step, escalate with reason AUDIT_WRITE_FAILURE.
