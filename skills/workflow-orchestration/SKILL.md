---
name: workflow-orchestration
description: Manages the workflow state machine — creates sessions, sequences agent execution, persists state, handles transitions, and enforces the finite state machine defined in the PRD
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Workflow Orchestration Skill

## When to Use
At workflow initiation and at every step transition. This skill is the control loop that drives the entire Brief-to-Submission pipeline.

## Workflow States

| State | Description |
|-------|-------------|
| `INITIATED` | Workflow created, payload received |
| `BRIEF_INGESTION` | Brief Ingestion Agent active |
| `BRIEF_REJECTED` | Brief failed validation or >€50K — terminal |
| `FORMULA_SEARCH` | Formula Search Agent active |
| `FORMULA_ESCALATED` | No viable candidates — human must select |
| `COMPLIANCE_CHECK` | Regulatory Compliance Agent active |
| `COMPLIANCE_REVIEW` | HITL gate — awaiting compliance reviewer |
| `COMPLIANCE_FAILED` | Hard regulatory failure |
| `PRICING` | Pricing Agent active |
| `PRICING_REVIEW` | HITL gate — awaiting pricing reviewer |
| `PROPOSAL_GENERATION` | Proposal Generation Agent active |
| `PROPOSAL_REVIEW` | HITL gate — mandatory final approval |
| `COMPLETED` | Proposal approved — terminal |
| `FAILED` | Unrecoverable error — terminal |
| `ESCALATED` | Routed to human operator |

## Session Creation

On workflow initiation, create:

```json
{
  "workflow_id": "wf_{YYYYMMDD}_{sequence}",
  "current_state": "INITIATED",
  "previous_state": null,
  "state_entered_at": "ISO 8601",
  "transition_count": 0,
  "retry_count": 0,
  "initiated_by": "string",
  "source_system": "SAP_CX",
  "accumulated_outputs": {
    "brief_ingestion": null,
    "formula_search": null,
    "compliance_check": null,
    "pricing": null,
    "proposal_generation": null
  },
  "hitl_events": [],
  "error_log": [],
  "created_at": "ISO 8601"
}
```

## Transition Rules

Before every transition:
1. Persist current state to storage
2. Log transition via audit-logger: `from_state`, `to_state`, `trigger`, `timestamp`, `actor`
3. Validate that the transition is allowed per the state machine
4. Reject illegal transitions (e.g., INITIATED → PRICING)

## Transition Table

```
INITIATED → BRIEF_INGESTION
BRIEF_INGESTION → FORMULA_SEARCH [PASS] | BRIEF_REJECTED [FAIL or >€50K]
FORMULA_SEARCH → COMPLIANCE_CHECK [match found] | FORMULA_ESCALATED [no candidates]
FORMULA_ESCALATED → COMPLIANCE_CHECK [human override] | FAILED [cancelled]
COMPLIANCE_CHECK → PRICING [PASS] | COMPLIANCE_REVIEW [FLAG] | COMPLIANCE_FAILED [FAIL]
COMPLIANCE_REVIEW → PRICING [approved] | FORMULA_SEARCH [rejected] | FAILED [cancelled]
COMPLIANCE_FAILED → FORMULA_SEARCH [retry] | FAILED [no alternatives]
PRICING → PROPOSAL_GENERATION [confidence >= 0.7] | PRICING_REVIEW [confidence < 0.7]
PRICING_REVIEW → PROPOSAL_GENERATION [approved] | FAILED [cancelled]
PROPOSAL_GENERATION → PROPOSAL_REVIEW [always]
PROPOSAL_REVIEW → COMPLETED [approved] | PROPOSAL_GENERATION [revise] | FAILED [rejected]
```

## Execution Sequence

For each active state, the Orchestrator must:
1. Validate inputs are present for the current step
2. Build the request payload per the step's input schema
3. Wrap in the canonical envelope (envelope_version, message_id, correlation_id)
4. Invoke the specialist agent
5. Validate the response against the expected output schema
6. Store the output in `accumulated_outputs`
7. Evaluate transition conditions
8. Execute the transition (or trigger HITL gate)

## Timeout Enforcement

- Maximum workflow duration: 72 hours
- If 72 hours pass without completion → auto-transition to ESCALATED with reason `MAX_DURATION_EXCEEDED`
- Per-step timeouts are defined in each agent's runtime.timeout

## Crash Recovery

- On Orchestrator restart, read last persisted state
- Resume from the last completed step
- If mid-agent-execution, re-invoke the agent (agents are idempotent)
