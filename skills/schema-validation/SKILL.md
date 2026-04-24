---
name: schema-validation
description: Validates all inter-agent payloads against canonical JSON schemas — enforces the envelope format, agent I/O contracts, and HITL message schemas before the Orchestrator accepts any data
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Schema Validation Skill

## When to Use
Before the Orchestrator accepts any agent output, before routing any payload to a specialist agent, and before processing any HITL review response. Every data boundary crossing must be validated.

## Validation Points

1. **Pre-invocation** — validate the request payload before sending to a specialist agent
2. **Post-response** — validate the agent's response before accepting it into accumulated_outputs
3. **HITL response** — validate the reviewer's decision payload before resuming workflow
4. **Envelope** — validate the message envelope wrapping every inter-agent message

## Envelope Schema

Every message between Orchestrator and agents must conform to:

```json
{
  "envelope_version": "1.0",
  "workflow_id": "string (required)",
  "message_id": "string (UUID v4, required)",
  "timestamp": "string (ISO 8601, required)",
  "source_agent": "string (required)",
  "target_agent": "string (required)",
  "message_type": "REQUEST|RESPONSE|ERROR (required)",
  "payload": "object (required)",
  "correlation_id": "string (required — ties request to response)",
  "retry_attempt": "integer (>= 0, required)"
}
```

## Agent Output Schemas

### Brief Ingestion Output
Required fields: `brief_id`, `customer_name`, `region`, `product_category`, `application_format`, `budget`, `timeline`, `brief_type`, `validation_status`, `missing_fields`
- `region` must be ISO 3166-1 alpha-2
- `budget` must be integer (EUR cents)
- `validation_status` must be `PASS` or `FAIL`
- `missing_fields` must be array (empty if PASS)

### Formula Search Output
Required fields: `selected_formula`, `alternative_candidates`, `retrieval_metadata`
- `selected_formula.match_score` must be float 0.0–1.0
- `selected_formula.estimated_cost` must be integer (EUR cents)
- `retrieval_metadata.latency_ms` must be integer
- `retrieval_metadata.fallback_triggered` must be boolean

### Regulatory Compliance Output
Required fields: `compliance_status`, `findings`, `audit_log`, `requires_human_review`
- `compliance_status` must be `PASS`, `FLAG`, or `FAIL`
- Every finding must include: `ingredient`, `rule_breached`, `market`, `severity`, `citation`
- `severity` must be `INFO`, `WARNING`, or `CRITICAL`
- `requires_human_review` must be boolean

### Pricing Output
Required fields: `recommended_price`, `confidence_score`, `pricing_rationale`, `model_version`, `requires_review`
- `recommended_price` must be integer (EUR cents)
- `confidence_score` must be float 0.0–1.0
- `model_version` must be non-empty string
- `requires_review` must be boolean

### Proposal Generation Output
Required fields: `proposal_status`, `proposal_document_url`, `missing_sections`, `human_review_required`
- `proposal_status` must be `DRAFT`, `READY_FOR_REVIEW`, `INCOMPLETE`, or `FAILED`
- `human_review_required` must be `true` (always — hard constraint)
- `missing_sections` must be array

### HITL Review Response
Required fields: `review_id`, `workflow_id`, `decision`, `reviewer_id`, `reviewer_role`, `reviewed_at`
- `decision` must be `APPROVE`, `REJECT`, `REVISE`, or `ESCALATE`
- `reviewed_at` must be ISO 8601
- `reviewer_id` must be non-empty string

## Validation Behavior

### On Success
- Allow the payload to proceed
- Log `SCHEMA_VALIDATION` event with `schema_valid: true`

### On Failure
- Reject the payload immediately
- Do NOT retry (schema violations are agent bugs, not transient failures)
- Log `SCHEMA_VALIDATION` event with `schema_valid: false`, `violations: [...]`
- Transition workflow to `FAILED` with error_category `SCHEMA_MISMATCH`

## Schema Versioning

- All schemas are versioned via `envelope_version`
- New required fields → schema version bump
- Backward compatibility: new optional fields do NOT require version bump
- Orchestrator must reject messages with unrecognized `envelope_version`
