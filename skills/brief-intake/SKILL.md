---
name: brief-intake
description: Orchestrates the brief ingestion step — routes raw SAP CX brief payload to the Brief Ingestion Agent and validates the structured output
license: UNLICENSED
allowed-tools: Read Bash
metadata:
  author: symrise
  version: "1.0.0"
  category: enterprise-workflow
---

# Brief Intake Skill

## When to Use
When a new workflow is initiated and the raw brief payload needs to be parsed and validated.

## Workflow Step
This is Step 1 of the Brief-to-Submission workflow.

## Input Schema
```json
{
  "workflow_id": "string",
  "raw_brief_text": "string",
  "uploaded_documents": ["string"],
  "sap_metadata": {
    "opportunity_id": "string",
    "account_id": "string",
    "created_date": "string"
  }
}
```

## Expected Output Schema
```json
{
  "brief_id": "string",
  "customer_name": "string",
  "region": "string (ISO 3166-1 alpha-2)",
  "product_category": "fine_fragrance|personal_care|home_care|industrial|other",
  "application_format": "string",
  "budget": "integer (EUR cents)",
  "timeline": "string (ISO 8601)",
  "brief_type": "string",
  "validation_status": "PASS|FAIL",
  "missing_fields": ["string"]
}
```

## Routing Logic
- If validation_status == "PASS" → proceed to Formula Search
- If validation_status == "FAIL" → reject workflow, return missing_fields to initiator
- If budget > 5000000 (€50K in cents) → route to manual process, exit automated workflow

## Audit Requirements
Log: workflow_id, brief_id, validation_status, missing_fields, timestamp
