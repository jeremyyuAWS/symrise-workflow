---
name: pricing-recommendation
description: Orchestrates the pricing step — routes formula and customer context to the Pricing Agent and enforces HITL gate on low-confidence predictions
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Pricing Recommendation Skill

## When to Use
After the Regulatory Compliance step returns PASS (or after human review clears a FLAG).

## Workflow Step
This is Step 4 of the Brief-to-Submission workflow.

## Input Schema
```json
{
  "workflow_id": "string",
  "formula_id": "string",
  "customer_segment": "string",
  "region": "string",
  "category": "string",
  "pricing_features": {
    "raw_material_cost": "integer",
    "volume_estimate": "integer",
    "customer_tier": "string",
    "competitive_index": "float"
  }
}
```

## Expected Output Schema
```json
{
  "recommended_price": "integer (EUR cents)",
  "confidence_score": "float (0.0–1.0)",
  "pricing_rationale": "string",
  "model_version": "string",
  "requires_review": "boolean"
}
```

## HITL Gate (Conditional)
- If confidence_score >= 0.7 → proceed to Proposal Generation
- If confidence_score < 0.7 → PAUSE workflow, route to Pricing Review Queue
  - Resume only after human reviewer approves or adjusts price with reviewer_id and timestamp

## Audit Requirements
Log: workflow_id, formula_id, recommended_price, confidence_score, model_version, requires_review, reviewer_id (if reviewed), timestamp
