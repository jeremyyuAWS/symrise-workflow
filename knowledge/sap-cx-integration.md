# SAP CX Integration Reference

## Brief Origination

Customer briefs originate in SAP CX (Sales Cloud) as opportunity records. The workflow is triggered when a sales representative creates or updates a brief with status `Ready for Processing`.

## Webhook Trigger

SAP CX sends a webhook to the API Gateway when:
- A new opportunity with `submission_type: sub_50k` reaches status `Ready for Processing`
- Webhook payload contains `opportunity_id` and `account_id`

## Brief Field Mapping

| SAP CX Field | Workflow Field | Type | Notes |
|-------------|---------------|------|-------|
| `OpportunityID` | `opportunity_id` | string | Primary key |
| `AccountID` | `account_id` | string | Customer identifier |
| `Name` | `raw_brief_text` (part of) | string | Opportunity name |
| `Description` | `raw_brief_text` (part of) | string | Full brief description |
| `ExpectedRevenue` | `budget` | integer | Convert to EUR cents |
| `Currency` | — | string | Must be EUR |
| `ExpectedCloseDate` | `timeline` | string | Convert to ISO 8601 |
| `OwnerID` | `initiated_by` | string | Sales rep identifier |
| `Region__c` | `region` | string | Map to ISO 3166-1 alpha-2 |
| `ProductCategory__c` | `product_category` | string | Map to enum |
| `ApplicationFormat__c` | `application_format` | string | Free text |
| `Attachments` | `uploaded_documents` | array | Brief documents, spec sheets |

## Field Normalization

The Brief Ingestion Agent must normalize:
- Region codes: SAP CX may use full names ("Germany") → map to ISO codes ("DE")
- Budget: SAP CX stores as decimal EUR → convert to integer EUR cents
- Timeline: SAP CX date format → ISO 8601
- Product category: SAP CX picklist values → workflow enum (`fine_fragrance`, `personal_care`, `home_care`, `industrial`, `other`)

## Authentication

- SAP CX API accessed via Azure AD OAuth2
- Service principal with read-only access to Opportunities and Attachments
- API base URL stored in Azure Key Vault: `SAP_CX_API_BASE`

## Rate Limits

- SAP CX API: 100 requests/minute
- Brief fetch timeout: 30 seconds
- Attachment download: individual timeout of 60 seconds per document
