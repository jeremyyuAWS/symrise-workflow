# Data Classification Policy

## Classifications

| Level | Label | Description |
|-------|-------|-------------|
| 1 | **Public** | Non-sensitive, may be shared externally |
| 2 | **Internal** | Internal use only, not for external distribution |
| 3 | **Confidential** | Business-sensitive, restricted access |
| 4 | **Highly Confidential** | Trade secrets, maximum protection required |

## Data Inventory

| Data Type | Classification | Encryption at Rest | Encryption in Transit | Access Logging | Export Control |
|-----------|:---:|:---:|:---:|:---:|:---:|
| Customer briefs | Confidential | Yes (AES-256) | Yes (TLS 1.3) | Yes | Restricted |
| Customer contact details | Confidential | Yes | Yes | Yes | GDPR controls |
| Formula compositions | Highly Confidential | Yes (AES-256) | Yes (TLS 1.3) | Yes | No export without approval |
| Formula ingredient lists | Highly Confidential | Yes | Yes | Yes | No export without approval |
| Pricing model weights | Confidential | Yes | Yes | Yes | Inference only — no model export |
| Pricing recommendations | Confidential | Yes | Yes | Yes | Restricted |
| Regulatory data (KB) | Internal | Yes | Yes | No | Source citations only |
| Proposals (draft) | Confidential | Yes | Yes | Yes | Watermarked |
| Proposals (final) | Confidential | Yes | Yes | Yes | Controlled distribution |
| Audit logs | Internal | Yes | Yes | Yes | Read-only, no delete |
| Workflow state | Internal | Yes | Yes | No | System internal |
| Reviewer identities | Confidential | Yes | Yes | Yes | GDPR controls |

## Agent Data Minimization

Each specialist agent receives only the data it needs:

| Agent | Receives | Does NOT Receive |
|-------|----------|-----------------|
| Brief Ingestion | Raw brief, SAP metadata | Formulas, pricing, compliance data |
| Formula Search | Validated brief summary, filters | Raw brief text, SAP metadata, pricing |
| Regulatory Compliance | Selected formula, ingredients, region | Customer details, budget, pricing |
| Pricing | Formula ID, region, category, features | Full brief, compliance findings, customer contact |
| Proposal Generation | All validated outputs | Raw brief text, model weights, full regulatory KB |
