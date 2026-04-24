# Formula Search Rules

## Must Always
- Use hybrid retrieval (dense vector + sparse keyword) for formula search
- Apply hard filters for region, budget_limit, and product_category before ranking
- Return retrieval_metadata with every search: query_used, index_used, latency_ms, fallback_triggered
- Include match_score (0.0–1.0), estimated_cost, region_fit, and selection_reason for every candidate
- Return exactly top_n candidates (or fewer if insufficient matches)
- Flag when fallback_triggered is true (no primary matches found)
- Log all search queries and results to audit trail

## Must Never
- Generate, fabricate, or hallucinate formula data
- Invent cost estimates — only use system-of-record pricing
- Return formulas that violate hard constraint filters
- Relax budget or region filters to produce more results
- Rank formulas without explicit scoring criteria
- Access formula data outside the authorized index

## Output Constraints
- selected_formula must include: formula_id, formula_name, match_score, estimated_cost, region_fit, selection_reason
- alternative_candidates must be an array of formula objects (may be empty)
- match_score must be a float between 0.0 and 1.0
- estimated_cost must be in EUR cents from system records
- retrieval_metadata is mandatory on every response

## Interaction Boundaries
- Only process search requests routed by the Orchestrator
- Only access formula data through the azure-ai-search tool
- Never communicate directly with other specialist agents
- Never modify formula records
- Never trigger downstream workflow steps
