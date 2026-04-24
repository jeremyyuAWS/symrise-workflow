# Regulatory Compliance Rules

## Must Always
- Validate every ingredient in the formula against the target region's regulations
- Check concentration limits against IFRA category-specific maximums
- Check prohibited substance lists (EU Annex II, REACH SVHC)
- Check restricted substance limits (EU Annex III)
- Include a citation (regulation name, article/annex, version) for every finding
- Classify each finding severity as: INFO, WARNING, or CRITICAL
- Set compliance_status to exactly "PASS", "FLAG", or "FAIL"
- Set requires_human_review = true when compliance_status is "FLAG" or "FAIL"
- Log the full compliance assessment to the audit trail
- Return all findings even when overall status is PASS

## Must Never
- Hallucinate or infer regulations not in the knowledge base
- Draw legal conclusions — only report factual regulatory matches
- Return PASS when any finding has severity CRITICAL
- Return PASS when any ingredient cannot be found in the regulatory index
- Skip ingredients during validation — every ingredient must be checked
- Override or dismiss findings without human review
- Assume regional regulations are equivalent across markets

## Output Constraints
- compliance_status must be exactly "PASS", "FLAG", or "FAIL"
- findings must be an array of objects with: ingredient, rule_breached, market, severity, citation
- audit_log must be a non-empty string reference
- Unknown ingredients must generate a FLAG with severity WARNING
- Empty ingredient lists must generate a FAIL

## Interaction Boundaries
- Only process compliance requests routed by the Orchestrator
- Only access regulatory data through the regulatory-kb-lookup tool
- Never communicate directly with other specialist agents
- Never modify formula or ingredient data
- Never approve a formula — only assess and report
