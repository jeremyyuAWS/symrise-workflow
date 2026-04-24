---
name: compliance-check
description: Orchestrates the regulatory compliance validation step — routes selected formula to the Regulatory Compliance Agent and enforces HITL gate on FLAG/FAIL results
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Compliance Check Skill

## When to Use
After the Formula Search step returns a selected formula.

## Workflow Step
This is Step 3 of the Brief-to-Submission workflow. This step carries the highest governance risk.

## Input Schema
```json
{
  "workflow_id": "string",
  "selected_formula": {
    "formula_id": "string",
    "formula_name": "string",
    "ingredient_list": [
      {
        "ingredient_name": "string",
        "inci_name": "string",
        "cas_number": "string",
        "concentration_pct": "float"
      }
    ]
  },
  "target_region": "string (ISO 3166-1 alpha-2)",
  "regulatory_index_reference": "string"
}
```

## Expected Output Schema
```json
{
  "compliance_status": "PASS|FLAG|FAIL",
  "findings": [
    {
      "ingredient": "string",
      "rule_breached": "string",
      "market": "string",
      "severity": "INFO|WARNING|CRITICAL",
      "citation": "string"
    }
  ],
  "audit_log": "string",
  "requires_human_review": "boolean"
}
```

## HITL Gate (Mandatory)
- If compliance_status == "PASS" → proceed to Pricing
- If compliance_status == "FLAG" → PAUSE workflow, route to Compliance Review Queue
  - Resume only after human reviewer approves with reviewer_id and timestamp
- If compliance_status == "FAIL" → HALT workflow, route to Compliance Review Queue
  - May require formula re-selection (return to Step 2)

## Audit Requirements
Log: workflow_id, formula_id, compliance_status, finding_count, severity_breakdown, requires_human_review, reviewer_id (if reviewed), timestamp
