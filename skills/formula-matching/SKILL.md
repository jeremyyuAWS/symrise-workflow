---
name: formula-matching
description: Orchestrates the formula search step — routes validated brief to the Formula Search Agent and processes ranked formula candidates
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Formula Matching Skill

## When to Use
After the Brief Ingestion step returns a PASS validation status.

## Workflow Step
This is Step 2 of the Brief-to-Submission workflow.

## Input Schema
```json
{
  "workflow_id": "string",
  "brief_json": {
    "brief_id": "string",
    "customer_name": "string",
    "region": "string",
    "product_category": "string",
    "application_format": "string",
    "budget": "integer",
    "timeline": "string"
  },
  "top_n": 5,
  "region_filters": ["string"],
  "budget_limit": "integer"
}
```

## Expected Output Schema
```json
{
  "selected_formula": {
    "formula_id": "string",
    "formula_name": "string",
    "match_score": "float (0.0–1.0)",
    "estimated_cost": "integer (EUR cents)",
    "region_fit": "string",
    "selection_reason": "string"
  },
  "alternative_candidates": [],
  "retrieval_metadata": {
    "query_used": "string",
    "index_used": "string",
    "latency_ms": "integer",
    "fallback_triggered": "boolean"
  }
}
```

## Routing Logic
- If selected_formula exists → proceed to Regulatory Compliance
- If fallback_triggered == true and no candidates → escalate to human reviewer
- If match_score < 0.3 for all candidates → flag for manual formula selection

## Audit Requirements
Log: workflow_id, query_used, candidate_count, top_match_score, fallback_triggered, timestamp
