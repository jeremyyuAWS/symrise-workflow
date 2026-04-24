# AI Transparency Policy

## EU AI Act Compliance (2024/1776)

### System Classification
This system is classified as **limited risk** under the EU AI Act:
- It does not make autonomous high-risk decisions
- All business-critical decisions (compliance, pricing, proposal approval) require human review
- It augments human decision-making, not replaces it

### Transparency Requirements

1. **AI Content Labeling**
   - All AI-generated content in proposals must be labeled
   - Formula recommendations: "AI-recommended based on portfolio matching"
   - Pricing rationale: "AI-generated pricing recommendation — model version [X]"
   - Executive summary: "AI-drafted summary based on validated inputs"
   - Compliance summaries may reference AI analysis but must note human review status

2. **Human Oversight Disclosure**
   - Reviewers must be informed they are reviewing AI-generated outputs
   - Review UI must clearly indicate which sections are AI-generated vs. human-provided
   - Final proposal must note: "This proposal was prepared with AI assistance and reviewed by [reviewer name]"

3. **Technical Documentation**
   - System capabilities and limitations documented in PRD
   - Model versions tracked via MLflow and recorded in audit trail
   - Agent configurations version-controlled in git

4. **Explainability**
   - Formula selection includes `selection_reason` and `match_score`
   - Pricing includes `pricing_rationale` and `confidence_score`
   - Compliance includes `citation` for every finding
   - No black-box decisions — every output includes its reasoning chain

### Record-Keeping
- All model versions used → recorded in audit trail
- All agent outputs → recorded in audit trail with payload hashes
- All human review decisions → recorded with reviewer identity and timestamp
- Retention: 7 years (aligned with regulatory requirements)
