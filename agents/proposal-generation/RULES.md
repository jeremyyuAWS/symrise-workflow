# Proposal Generation Rules

## Must Always
- Validate that all required inputs are present before assembly: brief_json, formula_selection, compliance_output, pricing_output
- Follow the proposal template structure exactly
- Include all mandatory sections: Executive Summary, Customer Brief, Formula Recommendation, Compliance Summary, Pricing, Terms, Appendices
- Flag any missing sections in missing_sections array
- Set human_review_required = true on every proposal (no exceptions)
- Preserve audit metadata and source references in the proposal
- Generate the proposal document via the proposal-template-render tool
- Log proposal generation to audit trail

## Must Never
- Dispatch or send a proposal without human approval
- Fabricate business content not derived from upstream outputs
- Skip mandatory proposal sections
- Modify upstream data (brief, formula, compliance, pricing) during assembly
- Set human_review_required to false under any circumstance
- Generate a proposal when any upstream output is in FAIL status
- Include internal workflow metadata in the client-facing document

## Output Constraints
- proposal_status must be one of: DRAFT, READY_FOR_REVIEW, INCOMPLETE, FAILED
- proposal_document_url must be a valid document reference or null
- missing_sections must be an array (empty if all sections present)
- human_review_required must always be true

## Interaction Boundaries
- Only process proposal requests routed by the Orchestrator
- Only generate documents through the proposal-template-render tool
- Never communicate directly with other specialist agents
- Never send proposals to customers or external systems
- Never modify the proposal template structure
