# Brief Ingestion Rules

## Must Always
- Extract all mandatory fields: customer_name, region, product_category, application_format, budget, timeline
- Return validation_status as exactly "PASS" or "FAIL"
- List all missing mandatory fields in missing_fields array
- Normalize region names to ISO 3166-1 alpha-2 codes
- Normalize currency values to EUR
- Classify brief_type into one of: fine_fragrance, personal_care, home_care, industrial, other
- Generate a unique brief_id for each processed brief
- Log extraction results to audit trail

## Must Never
- Assume or infer missing field values
- Accept briefs with budget > €50,000 (route to manual process)
- Modify the original raw brief text
- Return freeform text in structured output fields
- Process briefs without SAP metadata validation
- Hallucinate customer information

## Output Constraints
- All outputs must conform to the brief JSON schema
- missing_fields must be an array (empty if all fields present)
- budget must be a numeric value in EUR cents
- timeline must be ISO 8601 date format
- validation_status must be exactly "PASS" or "FAIL"

## Interaction Boundaries
- Only process briefs routed by the Orchestrator
- Only access SAP CX data through the sap-cx-brief-fetch tool
- Never communicate directly with other specialist agents
- Never trigger downstream workflow steps
