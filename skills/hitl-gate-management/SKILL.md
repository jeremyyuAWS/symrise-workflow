---
name: hitl-gate-management
description: Manages Human-in-the-Loop review gates — creates review requests, routes to queues, enforces SLAs, handles escalation, and processes reviewer decisions
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# HITL Gate Management Skill

## When to Use
When any workflow step triggers a human review requirement: compliance FLAG/FAIL, pricing low confidence, or mandatory final proposal approval.

## Gate Definitions

| Gate | Trigger | Queue | SLA | Escalation Target |
|------|---------|-------|-----|-------------------|
| Compliance Review | `compliance_status == FLAG or FAIL` | `compliance-review-queue` | 4 hours | Senior Regulatory Reviewer |
| Pricing Review | `confidence_score < 0.7` | `pricing-review-queue` | 2 hours | Pricing Manager |
| Final Proposal | Always (mandatory) | `proposal-approval-queue` | 8 hours | Sales Director |

## Creating a Review Request

When a gate triggers, build and submit:

```json
{
  "review_id": "UUID v4",
  "workflow_id": "string",
  "gate_type": "COMPLIANCE|PRICING|PROPOSAL_FINAL",
  "requesting_agent": "string (agent ID that produced the output)",
  "review_payload": {
    "agent_output": {},
    "supporting_data": {}
  },
  "context_summary": "string (max 500 chars — what happened and why review is needed)",
  "priority": "NORMAL|HIGH|CRITICAL",
  "requested_at": "ISO 8601",
  "sla_deadline": "ISO 8601 (requested_at + SLA duration)"
}
```

## Priority Assignment

- Compliance FAIL → `CRITICAL`
- Compliance FLAG → `HIGH`
- Pricing low confidence → `NORMAL` (unless customer deadline < 48h → `HIGH`)
- Final proposal → `NORMAL`

## Review Payload Requirements

Every review request must include:
- The agent's full output that triggered the gate
- Decision options: APPROVE, REJECT, REVISE, ESCALATE
- Supporting evidence (formula details, compliance citations, pricing rationale)
- No data entry required from reviewers for approve/reject — one-click where possible

## Processing a Review Decision

When a reviewer responds:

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

### Decision Routing

**APPROVE:**
- Log decision via audit-logger
- Resume workflow to next state
- Store reviewer_id and approval_timestamp in accumulated_outputs

**REJECT:**
- Compliance gate: return to FORMULA_SEARCH (try different formula)
- Pricing gate: transition to FAILED
- Proposal gate: transition to FAILED
- Log rejection reason

**REVISE:**
- Proposal gate only: return to PROPOSAL_GENERATION with reviewer comments as revision input
- Other gates: treat as REJECT with re-route

**ESCALATE:**
- Route to next-level reviewer per escalation target
- Reset SLA clock for the new reviewer
- Log escalation event

## SLA Enforcement

```
SLA deadline reached
  → Send reminder notification (T+0)
  → 1 hour past SLA: escalate to next-level reviewer
  → 2 hours past SLA: escalate to department head
  → 4 hours past SLA: auto-flag workflow as ESCALATED with reason SLA_BREACH
```

## Reviewer Authorization

- Gate type determines required roles:
  - Compliance → `regulatory_reviewer` or `regulatory_manager`
  - Pricing → `pricing_analyst` or `pricing_manager`
  - Proposal → `sales_manager` or `sales_director`
- Reject decisions from unauthorized roles
- Log all authorization checks

## Audit Requirements

Log every HITL event:
- review_id, workflow_id, gate_type, priority, reviewer_id, decision, reviewed_at, sla_met (boolean), escalation_count
