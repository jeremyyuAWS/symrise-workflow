# Workflow: Brief-to-Submission

## Overview
End-to-end automated workflow for sub-€50K fragrance opportunities, from SAP CX brief intake to submission-ready proposal.

## Trigger
SAP CX webhook: opportunity with `submission_type: sub_50k` reaches status `Ready for Processing`.

## Steps

### Step 1 — Brief Ingestion
- **Agent:** brief-ingestion
- **Skill:** brief-intake
- **Input:** Raw SAP CX brief payload
- **Output:** Structured validated brief JSON
- **Gate:** Budget > €50K → reject (route to manual process)
- **Gate:** Missing mandatory fields → reject (return to initiator)
- **On success:** → Step 2

### Step 2 — Formula Search
- **Agent:** formula-search
- **Skill:** formula-matching
- **Input:** Validated brief JSON, region filters, budget limit
- **Output:** Selected formula + alternatives with match scores
- **Gate:** No candidates or all match_score < 0.3 → escalate to human
- **On success:** → Step 3

### Step 3 — Regulatory Compliance
- **Agent:** regulatory-compliance
- **Skill:** compliance-check
- **Input:** Selected formula, ingredients, target region
- **Output:** Compliance status + findings with citations
- **HITL Gate:** FLAG → Compliance Review Queue (SLA: 4h)
- **HITL Gate:** FAIL → Compliance Review Queue (may loop to Step 2)
- **On PASS or APPROVE:** → Step 4

### Step 4 — Pricing
- **Agent:** pricing
- **Skill:** pricing-recommendation
- **Input:** Formula ID, customer segment, region, pricing features
- **Output:** Recommended price, confidence score, rationale
- **HITL Gate:** confidence < 0.7 → Pricing Review Queue (SLA: 2h)
- **On confidence >= 0.7 or APPROVE:** → Step 5

### Step 5 — Proposal Generation
- **Agent:** proposal-generation
- **Skill:** proposal-assembly
- **Input:** All accumulated outputs from Steps 1–4
- **Output:** Rendered proposal document (PDF/DOCX)
- **HITL Gate:** Always mandatory → Final Approval Queue (SLA: 8h)
- **On APPROVE:** → COMPLETED
- **On REVISE:** → Re-run Step 5 with reviewer comments

## Terminal States
- **COMPLETED** — Proposal approved, submission-ready
- **FAILED** — Unrecoverable error or human cancellation
- **BRIEF_REJECTED** — Brief invalid or budget > €50K

## Cross-Cutting Concerns
- **Orchestration:** workflow-orchestration skill manages state machine
- **HITL Gates:** hitl-gate-management skill handles review queues and SLAs
- **Errors:** error-recovery skill handles retries, fallbacks, circuit breakers
- **Audit:** audit-logging skill logs every event (zero gaps)
- **Schemas:** schema-validation skill validates every inter-agent payload

## Sequence

```
SAP CX → Webhook → API Gateway → Orchestrator
  → [Hook: on-workflow-start]
  → Brief Ingestion Agent
    → [Hook: on-step-complete]
  → Formula Search Agent
    → [Hook: on-step-complete]
  → Regulatory Compliance Agent
    → [Hook: on-step-complete]
    → [Hook: on-hitl-gate] (if FLAG/FAIL)
      → [Hook: on-hitl-decision] (when reviewer responds)
  → Pricing Agent
    → [Hook: on-step-complete]
    → [Hook: on-hitl-gate] (if confidence < 0.7)
      → [Hook: on-hitl-decision] (when reviewer responds)
  → Proposal Generation Agent
    → [Hook: on-step-complete]
    → [Hook: on-hitl-gate] (always)
      → [Hook: on-hitl-decision] (when reviewer responds)
  → [Hook: on-workflow-complete]
```

## Max Duration
72 hours. Auto-escalate if exceeded.
