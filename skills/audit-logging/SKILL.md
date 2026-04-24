---
name: audit-logging
description: Manages the immutable audit trail — logs every workflow event (state transitions, agent calls, HITL decisions, errors) with tamper detection and ensures zero audit gaps
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Audit Logging Skill

## When to Use
At every workflow event. This skill must be invoked for every state transition, agent invocation, agent response, HITL request, HITL decision, error, retry, and escalation. Zero exceptions.

## Audit Entry Schema

Every event produces an immutable log entry:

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

## Event Types and Required Details

### STATE_TRANSITION
```json
{
  "from_state": "string",
  "to_state": "string",
  "trigger": "string (condition that caused transition)",
  "actor": { "type": "AGENT|HUMAN", "id": "orchestrator|reviewer_id" }
}
```

### AGENT_INVOCATION
```json
{
  "target_agent": "string",
  "input_payload_hash": "SHA-256",
  "correlation_id": "string",
  "retry_attempt": 0
}
```

### AGENT_RESPONSE
```json
{
  "source_agent": "string",
  "output_payload_hash": "SHA-256",
  "correlation_id": "string",
  "latency_ms": 0,
  "schema_valid": true
}
```

### HITL_REQUEST
```json
{
  "review_id": "string",
  "gate_type": "COMPLIANCE|PRICING|PROPOSAL_FINAL",
  "priority": "NORMAL|HIGH|CRITICAL",
  "sla_deadline": "ISO 8601",
  "requesting_agent": "string"
}
```

### HITL_DECISION
```json
{
  "review_id": "string",
  "decision": "APPROVE|REJECT|REVISE|ESCALATE",
  "reviewer_id": "string",
  "reviewer_role": "string",
  "sla_met": true,
  "time_to_decision_ms": 0
}
```

### ERROR
```json
{
  "error_code": "string",
  "error_category": "VALIDATION|TIMEOUT|DEPENDENCY|INTERNAL|SCHEMA_MISMATCH",
  "recoverable": true,
  "source_agent": "string",
  "error_message": "string"
}
```

## Immutability Rules

- Append-only. No updates. No deletes. Ever.
- Every entry gets a unique audit_id (UUID v4)
- Every entry includes a SHA-256 hash of the payload for tamper detection
- Audit entries must be written before the action they describe completes (write-ahead logging)

## Storage Destinations

1. **Azure Monitor Logs** — real-time query and alerting (30-day hot retention)
2. **Azure Blob Storage (cold)** — immutable blob with legal hold (7-year retention for regulatory compliance)

Both destinations must be written to. If either write fails, retry up to 5 times with exponential backoff.

## Audit Failure Handling

Audit log write failure is a critical system event.

- If audit write fails after 5 retries → halt the workflow step (do not proceed without audit)
- Alert infrastructure team immediately
- Workflow enters `ESCALATED` state with reason `AUDIT_WRITE_FAILURE`
- Target: 99.99% audit write availability

## Integrity Verification

- Daily integrity check: verify all audit entries for completed workflows form a complete chain (no gaps)
- Chain validation: every STATE_TRANSITION entry must have a matching prior state
- Hash verification: spot-check payload hashes against stored payloads
- Alert on any integrity violation

## Audit Requirements for This Skill

This skill is self-referential — it must log its own failures and recovery attempts.
