---
name: proposal-assembly
description: Orchestrates the final proposal generation step — routes all validated outputs to the Proposal Generation Agent and enforces mandatory final human approval gate
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Proposal Assembly Skill

## When to Use
After the Pricing step completes (either with high confidence or after human review).

## Workflow Step
This is Step 5 (final) of the Brief-to-Submission workflow.

## Input Schema
```json
{
  "workflow_id": "string",
  "brief_json": {},
  "formula_selection": {
    "formula_id": "string",
    "formula_name": "string",
    "match_score": "float",
    "estimated_cost": "integer",
    "selection_reason": "string"
  },
  "compliance_output": {
    "compliance_status": "string",
    "findings": [],
    "reviewer_id": "string (if reviewed)"
  },
  "pricing_output": {
    "recommended_price": "integer",
    "confidence_score": "float",
    "pricing_rationale": "string",
    "model_version": "string"
  },
  "template_reference": "string"
}
```

## Expected Output Schema
```json
{
  "proposal_status": "DRAFT|READY_FOR_REVIEW|INCOMPLETE|FAILED",
  "proposal_document_url": "string|null",
  "missing_sections": ["string"],
  "human_review_required": true
}
```

## HITL Gate (Mandatory — Always)
- Regardless of proposal_status, human_review_required is ALWAYS true
- Route to Final Approval Queue
- Resume and mark workflow COMPLETED only after:
  - Human reviewer approves with reviewer_id and approval_timestamp
  - All missing_sections are resolved (if any)

## Audit Requirements
Log: workflow_id, proposal_status, missing_sections, reviewer_id, approval_timestamp, final_document_url, timestamp
