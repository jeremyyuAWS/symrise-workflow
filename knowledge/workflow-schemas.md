# Canonical Workflow Schemas

All inter-agent communication must conform to these schemas. No deviations.

## Message Envelope

Every message between Orchestrator and specialist agents:

```json
{
  "envelope_version": "1.0",
  "workflow_id": "string",
  "message_id": "UUID v4",
  "timestamp": "ISO 8601",
  "source_agent": "string",
  "target_agent": "string",
  "message_type": "REQUEST|RESPONSE|ERROR",
  "payload": {},
  "correlation_id": "UUID v4 — ties request to response",
  "retry_attempt": 0
}
```

## Error Payload

```json
{
  "error_code": "string",
  "error_category": "VALIDATION|TIMEOUT|DEPENDENCY|INTERNAL|SCHEMA_MISMATCH",
  "error_message": "string",
  "recoverable": true,
  "suggested_action": "RETRY|FALLBACK|ESCALATE|ABORT"
}
```

## HITL Review Request

```json
{
  "review_id": "UUID v4",
  "workflow_id": "string",
  "gate_type": "COMPLIANCE|PRICING|PROPOSAL_FINAL",
  "requesting_agent": "string",
  "review_payload": {},
  "context_summary": "string (max 500 chars)",
  "priority": "NORMAL|HIGH|CRITICAL",
  "requested_at": "ISO 8601",
  "sla_deadline": "ISO 8601"
}
```

## HITL Review Response

```json
{
  "review_id": "string",
  "workflow_id": "string",
  "decision": "APPROVE|REJECT|REVISE|ESCALATE",
  "reviewer_id": "string",
  "reviewer_role": "string",
  "reviewed_at": "ISO 8601",
  "comments": "string (max 1000 chars)",
  "adjustments": {},
  "approval_signature": "SHA-256 hash"
}
```

## Workflow State Object

```json
{
  "workflow_id": "wf_{YYYYMMDD}_{sequence}",
  "current_state": "string",
  "previous_state": "string|null",
  "state_entered_at": "ISO 8601",
  "transition_count": 0,
  "retry_count": 0,
  "initiated_by": "string",
  "source_system": "SAP_CX",
  "accumulated_outputs": {
    "brief_ingestion": "object|null",
    "formula_search": "object|null",
    "compliance_check": "object|null",
    "pricing": "object|null",
    "proposal_generation": "object|null"
  },
  "hitl_events": [],
  "error_log": [],
  "created_at": "ISO 8601"
}
```

## Audit Log Entry

```json
{
  "audit_id": "UUID v4",
  "workflow_id": "string",
  "timestamp": "ISO 8601",
  "event_type": "STATE_TRANSITION|AGENT_INVOCATION|AGENT_RESPONSE|HITL_REQUEST|HITL_DECISION|ERROR|RETRY|ESCALATION|WORKFLOW_INITIATED|WORKFLOW_COMPLETED|WORKFLOW_FAILED|SCHEMA_VALIDATION",
  "actor": {
    "type": "AGENT|HUMAN|SYSTEM",
    "id": "string",
    "role": "string"
  },
  "details": {},
  "previous_state": "string|null",
  "new_state": "string|null",
  "data_hash": "SHA-256 of payload"
}
```
