---
name: error-recovery
description: Handles agent failures, retries, fallbacks, circuit breakers, escalation, and dead letter queue routing per the error handling strategy in the PRD
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Error Recovery Skill

## When to Use
When any specialist agent fails, times out, returns an invalid response, or when a tool dependency is unavailable.

## Error Classification

| Category | Retryable | Example |
|----------|-----------|---------|
| `VALIDATION` | No | Missing required field, schema mismatch, budget threshold |
| `TIMEOUT` | Yes (up to 3) | Agent exceeded timeout, external API slow |
| `DEPENDENCY` | Yes (up to 2) | Azure AI Search down, Databricks unreachable |
| `INTERNAL` | No | Agent logic error, unexpected exception |
| `SCHEMA_MISMATCH` | No | Agent response doesn't match expected output schema |

## Error Payload Schema

When an error occurs, construct:

```json
{
  "error_code": "string (unique error identifier)",
  "error_category": "VALIDATION|TIMEOUT|DEPENDENCY|INTERNAL|SCHEMA_MISMATCH",
  "error_message": "string (human-readable description)",
  "recoverable": true,
  "suggested_action": "RETRY|FALLBACK|ESCALATE|ABORT",
  "source_agent": "string",
  "workflow_id": "string",
  "step": "string",
  "timestamp": "ISO 8601"
}
```

## Retry Policy

```json
{
  "max_retries": 3,
  "backoff_strategy": "exponential",
  "base_delay_seconds": 2,
  "max_delay_seconds": 30,
  "retry_on": ["TIMEOUT", "DEPENDENCY"],
  "no_retry_on": ["VALIDATION", "INTERNAL", "SCHEMA_MISMATCH"]
}
```

### Retry Execution

1. Check error category against `retry_on` list
2. If not retryable → skip to fallback/escalation
3. Increment `retry_count` in workflow state
4. Calculate delay: `min(base_delay * 2^retry_count, max_delay)`
5. Wait delay
6. Re-invoke the same agent with the same input
7. Log each retry attempt via audit-logger
8. If max_retries exceeded → proceed to fallback

## Fallback Logic

If retries are exhausted and a fallback agent is configured:

1. Check `agents.<name>.fallback` in orchestrator configuration
2. If fallback exists → invoke fallback agent with same input
3. If fallback also fails → proceed to escalation
4. If no fallback configured → proceed directly to escalation

Currently configured fallbacks:
- `formula-search` → `formula-search-v0` (previous version)
- All other agents → no fallback (proceed to escalation)

## Escalation

When retries and fallbacks are exhausted:

1. Transition workflow to `ESCALATED` state
2. Build escalation payload:
   ```json
   {
     "workflow_id": "string",
     "failed_step": "string",
     "error_history": [],
     "retry_attempts": 0,
     "fallback_attempted": false,
     "all_accumulated_outputs": {},
     "escalation_reason": "string",
     "escalated_at": "ISO 8601"
   }
   ```
3. Route to human operator queue
4. Log escalation via audit-logger

## Circuit Breaker

Protects against cascade failures when tool endpoints are down.

### Configuration

```json
{
  "failure_threshold": 5,
  "window_seconds": 600,
  "cooldown_seconds": 300
}
```

### Logic

1. Track failures per tool endpoint in a sliding window (10 minutes)
2. If failures >= 5 within the window → TRIP circuit breaker for that endpoint
3. All workflows hitting that tool → `ESCALATED` with reason `DEPENDENCY_CIRCUIT_OPEN`
4. After 5-minute cooldown → allow one probe request
5. If probe succeeds → close circuit, resume normal operation
6. If probe fails → keep circuit open, reset cooldown

### Circuit States

- `CLOSED` — normal operation, requests pass through
- `OPEN` — all requests blocked, waiting for cooldown
- `HALF_OPEN` — one probe request allowed to test recovery

## Dead Letter Queue

Workflows that exhaust all recovery options:

1. Serialize full workflow state snapshot:
   ```json
   {
     "workflow_id": "string",
     "final_state": "string",
     "accumulated_outputs": {},
     "error_history": [],
     "retry_history": [],
     "escalation_history": [],
     "dlq_reason": "string",
     "entered_dlq_at": "ISO 8601"
   }
   ```
2. Write to dead letter queue (Azure Service Bus)
3. Log DLQ entry via audit-logger
4. DLQ retention: 90 days
5. Human operator reviews and either re-initiates or closes

## Audit Requirements

Log every error event:
- error_code, error_category, recoverable, action_taken, retry_attempt, fallback_used, escalated, workflow_id, step, timestamp
