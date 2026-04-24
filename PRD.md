# Agent Architecture for Symrise One-Click Brief-to-Submission Workflow

**Product Name:** Symrise Agentic Workflow System — Brief-to-Submission

---

## 1. Executive Summary

This system automates the end-to-end sub-€50K fragrance opportunity workflow from customer brief intake to final proposal generation.

The objective is not chatbot interaction.

The objective is:

**Controlled enterprise workflow execution**

This includes:

- structured brief intake
- formula matching
- regulatory validation
- pricing recommendation
- proposal generation
- human review gates
- auditability
- governance
- final submission readiness

The architecture must be built as a governed multi-agent system with strict orchestration, deterministic outputs, and clear human intervention points.

This reflects the Symrise business case for replacing fragmented manual workflows across SAP CX, formula selection, regulatory validation, pricing, and proposal generation.

---

## 2. Core Design Principles

**Principle 1 — One Orchestrator Only**

Only one agent controls workflow state.

No multi-manager chaos.

**Principle 2 — Narrow Specialist Agents**

Each agent performs one domain-specific task only.

No broad "super agents."

**Principle 3 — JSON-Only Inter-Agent Communication**

No paragraphs.

No freeform language.

Strict canonical schemas only.

**Principle 4 — Explicit HITL Gates**

Compliance and pricing must support forced human approval.

**Principle 5 — Full Observability**

Every decision must be traceable.

---

## 3. Agent Hierarchy

```
User Input
   |
Orchestrator Agent
   |
--------------------------------------
| Brief Ingestion Agent              |
| Formula Search Agent               |
| Regulatory Compliance Agent        |
| Pricing Agent                      |
| Proposal Generation Agent          |
--------------------------------------
   |
Human Review Gates
   |
Final Proposal Output
```

---

## 4. Agent 1 — Orchestrator Agent

### Role

Master workflow controller.

This is the control plane brain.

It does not perform domain logic.

It manages execution.

### Responsibilities

- receives workflow initiation
- creates workflow session
- maintains workflow state
- sequences execution steps
- routes payloads to specialist agents
- handles retries
- handles exceptions
- manages escalation logic
- triggers HITL review
- stores audit trail
- aggregates final outputs
- determines workflow completion

### Inputs

```json
{
  "workflow_id": "",
  "source_system": "SAP_CX",
  "raw_brief_payload": {},
  "initiated_by": "",
  "submission_type": "sub_50k"
}
```

### Outputs

```json
{
  "workflow_id": "",
  "status": "",
  "current_step": "",
  "assigned_agent": "",
  "review_required": false,
  "final_submission_ready": false,
  "audit_log_reference": ""
}
```

### Rules

Must never:

- invent business decisions
- perform pricing
- perform compliance interpretation

Only coordination.

### Failure Handling

1. retry specialist agent
2. route to fallback agent
3. escalate to human reviewer

### HITL Trigger Logic

- Compliance = FLAG → Compliance Review Queue
- Pricing Confidence < threshold → Pricing Review Queue
- Proposal Finalization → Final Human Approval

---

## 5. Agent 2 — Brief Ingestion Agent

### Role

Transform raw SAP CX brief into structured validated JSON.

### Responsibilities

- parse raw brief
- extract required fields
- validate completeness
- normalize terminology
- classify brief type
- apply €50K threshold gate
- reject incomplete submissions

### Inputs

```json
{
  "raw_brief_text": "",
  "uploaded_documents": [],
  "sap_metadata": {}
}
```

### Outputs

```json
{
  "brief_id": "",
  "customer_name": "",
  "region": "",
  "product_category": "",
  "application_format": "",
  "budget": "",
  "timeline": "",
  "brief_type": "",
  "validation_status": "PASS|FAIL",
  "missing_fields": []
}
```

### Rules

If Budget > €50K → route manual process

If mandatory fields missing → reject workflow

### Critical Constraint

No assumptions.

Missing fields must remain null.

---

## 6. Agent 3 — Formula Search Agent

### Role

Find best candidate formulas from portfolio.

This is the highest-value AI agent.

### Responsibilities

- vector similarity search
- keyword search
- dense + sparse retrieval
- hard filtering
- candidate ranking
- cost fit evaluation
- regional suitability evaluation
- fallback detection

### Inputs

```json
{
  "brief_json": {},
  "top_n": 5,
  "region_filters": [],
  "budget_limit": ""
}
```

### Outputs

```json
{
  "selected_formula": {
    "formula_id": "",
    "formula_name": "",
    "match_score": 0,
    "estimated_cost": 0,
    "region_fit": "",
    "selection_reason": ""
  },
  "alternative_candidates": [],
  "retrieval_metadata": {
    "query_used": "",
    "index_used": "",
    "latency_ms": 0,
    "fallback_triggered": false
  }
}
```

### Rules

Must not:

- generate fake formulas
- invent cost estimates

Only retrieved system records allowed.

---

## 7. Agent 4 — Regulatory Compliance Agent

### Role

Validate formula against regional compliance requirements.

Highest governance risk.

### Responsibilities

- ingredient validation
- prohibited substance detection
- concentration checks
- labeling validation
- regional rule validation
- source citation retrieval
- severity scoring

### Inputs

```json
{
  "selected_formula": {},
  "target_region": "",
  "ingredient_list": [],
  "regulatory_index_reference": ""
}
```

### Outputs

```json
{
  "compliance_status": "PASS|FLAG|FAIL",
  "findings": [
    {
      "ingredient": "",
      "rule_breached": "",
      "market": "",
      "severity": "",
      "citation": ""
    }
  ],
  "audit_log": "",
  "requires_human_review": true
}
```

### Rules

Never hallucinate regulations.

Only KB/RAG source citations allowed.

No inferred legal conclusions.

---

## 8. Agent 5 — Pricing Agent

### Role

Generate recommended commercial pricing.

### Responsibilities

- retrieve pricing features
- call pricing model endpoint
- apply regional pricing logic
- evaluate confidence score
- generate pricing rationale
- escalate low confidence

### Inputs

```json
{
  "formula_id": "",
  "customer_segment": "",
  "region": "",
  "category": "",
  "pricing_features": {}
}
```

### Outputs

```json
{
  "recommended_price": 0,
  "confidence_score": 0,
  "pricing_rationale": "",
  "model_version": "",
  "requires_review": false
}
```

### Rules

If confidence < threshold → mandatory HITL

---

## 9. Agent 6 — Proposal Generation Agent

### Role

Create final submission-ready proposal.

### Responsibilities

- assemble all validated outputs
- populate proposal template
- generate narrative sections
- validate required sections
- produce PDF/Word output
- preserve audit metadata

### Inputs

```json
{
  "brief_json": {},
  "formula_selection": {},
  "compliance_output": {},
  "pricing_output": {},
  "template_reference": ""
}
```

### Outputs

```json
{
  "proposal_status": "",
  "proposal_document_url": "",
  "missing_sections": [],
  "human_review_required": true
}
```

### Rules

No proposal dispatch without human approval.

Mandatory review always.

---

## 10. Non-Agent Tool Layer

These are tools, not agents.

Critical distinction.

### Systems

| System | Function |
|--------|----------|
| SAP CX | brief intake |
| Azure AI Search | formula vector retrieval |
| Databricks | feature store + pricing model |
| Regulatory KB | RAG retrieval |
| MLflow | model versioning |
| UiPath | future submission dispatch |
| Power Automate | future notifications |
| Azure Monitor | audit trail logging |

---

## 11. Settings Control Plane

Admin must manage:

- agent IDs
- API endpoints
- retries
- timeout thresholds
- fallback agents
- prompt versions
- escalation rules
- HITL thresholds
- environment mode
- observability hooks

This is effectively:

**Agent Governance Platform**

not "settings."

---

## 12. Workflow State Machine

Every workflow is a finite state machine.

No ambiguity. No implicit transitions. Every state is auditable.

### States

| State | Description |
|-------|-------------|
| `INITIATED` | Workflow created, payload received, not yet processed |
| `BRIEF_INGESTION` | Brief Ingestion Agent is active |
| `BRIEF_REJECTED` | Brief failed validation or exceeded €50K — terminal |
| `FORMULA_SEARCH` | Formula Search Agent is active |
| `FORMULA_ESCALATED` | No viable candidates — human must select formula manually |
| `COMPLIANCE_CHECK` | Regulatory Compliance Agent is active |
| `COMPLIANCE_REVIEW` | HITL gate — awaiting human compliance reviewer |
| `COMPLIANCE_FAILED` | Hard regulatory failure — may loop to `FORMULA_SEARCH` or terminal |
| `PRICING` | Pricing Agent is active |
| `PRICING_REVIEW` | HITL gate — awaiting human pricing reviewer |
| `PROPOSAL_GENERATION` | Proposal Generation Agent is active |
| `PROPOSAL_REVIEW` | HITL gate — mandatory final human approval |
| `COMPLETED` | Proposal approved, submission-ready — terminal |
| `FAILED` | Unrecoverable error — terminal |
| `ESCALATED` | Routed to human operator — semi-terminal until resolved |

### Transition Table

```
INITIATED
  → BRIEF_INGESTION

BRIEF_INGESTION
  → FORMULA_SEARCH          [validation_status == PASS]
  → BRIEF_REJECTED          [validation_status == FAIL || budget > €50K]

FORMULA_SEARCH
  → COMPLIANCE_CHECK        [selected_formula exists && match_score >= 0.3]
  → FORMULA_ESCALATED       [no candidates || all match_score < 0.3]

FORMULA_ESCALATED
  → COMPLIANCE_CHECK        [human provides formula override]
  → FAILED                  [human cancels workflow]

COMPLIANCE_CHECK
  → PRICING                 [compliance_status == PASS]
  → COMPLIANCE_REVIEW       [compliance_status == FLAG]
  → COMPLIANCE_FAILED       [compliance_status == FAIL]

COMPLIANCE_REVIEW
  → PRICING                 [human approves]
  → FORMULA_SEARCH          [human rejects — try different formula]
  → FAILED                  [human cancels workflow]

COMPLIANCE_FAILED
  → FORMULA_SEARCH          [retry with different formula]
  → FAILED                  [no alternative formulas || human cancels]

PRICING
  → PROPOSAL_GENERATION     [confidence_score >= 0.7]
  → PRICING_REVIEW          [confidence_score < 0.7]

PRICING_REVIEW
  → PROPOSAL_GENERATION     [human approves or adjusts price]
  → FAILED                  [human cancels workflow]

PROPOSAL_GENERATION
  → PROPOSAL_REVIEW         [always — mandatory gate]

PROPOSAL_REVIEW
  → COMPLETED               [human approves]
  → PROPOSAL_GENERATION     [human requests revisions]
  → FAILED                  [human rejects]
```

### State Persistence

```json
{
  "workflow_id": "wf_20260424_001",
  "current_state": "COMPLIANCE_CHECK",
  "previous_state": "FORMULA_SEARCH",
  "state_entered_at": "2026-04-24T10:32:15Z",
  "transition_count": 3,
  "retry_count": 0,
  "accumulated_outputs": {
    "brief_ingestion": {},
    "formula_search": {},
    "compliance_check": null,
    "pricing": null,
    "proposal_generation": null
  },
  "hitl_events": [],
  "error_log": []
}
```

### Rules

- Every state transition must be logged with: `from_state`, `to_state`, `trigger`, `timestamp`, `actor` (agent ID or human reviewer ID)
- State must be persisted before agent invocation — crash recovery reads last persisted state
- No implicit state transitions. The Orchestrator must explicitly authorize every transition
- Maximum workflow duration: 72 hours. After 72 hours without completion → auto-escalate to human operator

---

## 13. Canonical Data Schemas

All inter-agent communication uses strict schemas.

No deviation. No optional "notes" fields. No freeform text payloads.

### 13.1 Workflow Envelope

Every message between Orchestrator and specialist agents is wrapped in this envelope:

```json
{
  "envelope_version": "1.0",
  "workflow_id": "string",
  "message_id": "string (UUID v4)",
  "timestamp": "string (ISO 8601)",
  "source_agent": "string (agent ID)",
  "target_agent": "string (agent ID)",
  "message_type": "REQUEST|RESPONSE|ERROR",
  "payload": {},
  "correlation_id": "string (traces request-response pairs)",
  "retry_attempt": 0
}
```

### 13.2 Error Payload

```json
{
  "error_code": "string",
  "error_category": "VALIDATION|TIMEOUT|DEPENDENCY|INTERNAL|SCHEMA_MISMATCH",
  "error_message": "string",
  "recoverable": true,
  "suggested_action": "RETRY|FALLBACK|ESCALATE|ABORT"
}
```

### 13.3 HITL Review Request

```json
{
  "review_id": "string (UUID v4)",
  "workflow_id": "string",
  "gate_type": "COMPLIANCE|PRICING|PROPOSAL_FINAL",
  "requesting_agent": "string",
  "review_payload": {},
  "context_summary": "string (max 500 chars)",
  "priority": "NORMAL|HIGH|CRITICAL",
  "requested_at": "string (ISO 8601)",
  "sla_deadline": "string (ISO 8601)"
}
```

### 13.4 HITL Review Response

```json
{
  "review_id": "string",
  "workflow_id": "string",
  "decision": "APPROVE|REJECT|REVISE|ESCALATE",
  "reviewer_id": "string",
  "reviewer_role": "string",
  "reviewed_at": "string (ISO 8601)",
  "comments": "string (max 1000 chars)",
  "adjustments": {},
  "approval_signature": "string (hash)"
}
```

### Schema Validation Rules

- Every agent output must be validated against its schema before the Orchestrator accepts it
- Schema violations → immediate error, no retry (fix the agent, not the data)
- Schema versioning is mandatory — `envelope_version` tracks this
- New fields require schema version bump and backward compatibility period

---

## 14. Error Handling & Recovery

### Error Classification

| Category | Retry? | Example |
|----------|--------|---------|
| `VALIDATION` | No | Missing required field, schema mismatch, budget threshold exceeded |
| `TIMEOUT` | Yes (up to 3) | Agent execution exceeded timeout, external API slow |
| `DEPENDENCY` | Yes (up to 2) | Azure AI Search unavailable, Databricks endpoint down |
| `INTERNAL` | No | Agent logic error, unexpected exception |
| `SCHEMA_MISMATCH` | No | Agent returned response not matching expected output schema |

### Retry Policy

```json
{
  "max_retries": 3,
  "backoff_strategy": "exponential",
  "base_delay_seconds": 2,
  "max_delay_seconds": 30,
  "retry_on": ["TIMEOUT", "DEPENDENCY"],
  "no_retry_on": ["VALIDATION", "INTERNAL", "SCHEMA_MISMATCH"]
}
```

### Escalation Ladder

```
Agent fails
  → Retry (if retryable, up to max_retries)
    → Fallback agent (if configured)
      → Human escalation (always available as final fallback)
        → Workflow FAILED (if human cancels or 72h SLA exceeded)
```

### Circuit Breaker

If any single tool endpoint fails 5 times in 10 minutes across any workflow:

- Trip circuit breaker for that endpoint
- All workflows hitting that tool → `ESCALATED` state with reason `DEPENDENCY_CIRCUIT_OPEN`
- Auto-retry after 5-minute cooldown
- If still failing after cooldown → alert infrastructure team

### Dead Letter Queue

Failed workflows that exhaust all recovery options:

- Serialized to dead letter queue with full state snapshot
- Include: workflow state, all accumulated outputs, error history, retry history
- Human operator reviews and either re-initiates or closes
- DLQ retention: 90 days

---

## 15. Human-in-the-Loop (HITL) Design

### Gate Definitions

| Gate | Trigger | Queue | SLA | Escalation |
|------|---------|-------|-----|------------|
| Compliance Review | `compliance_status == FLAG` | `compliance-review-queue` | 4 hours | → Senior Regulatory Reviewer |
| Pricing Review | `confidence_score < 0.7` | `pricing-review-queue` | 2 hours | → Pricing Manager |
| Final Proposal | Always (mandatory) | `proposal-approval-queue` | 8 hours | → Sales Director |

### Review Queue Architecture

Each queue is a persistent ordered list.

```
Queue Entry:
{
  "review_id": "UUID",
  "workflow_id": "string",
  "gate_type": "COMPLIANCE|PRICING|PROPOSAL_FINAL",
  "priority": "NORMAL|HIGH|CRITICAL",
  "entered_at": "ISO 8601",
  "sla_deadline": "ISO 8601",
  "assigned_to": "string|null",
  "status": "PENDING|IN_REVIEW|DECIDED"
}
```

### Priority Rules

- Compliance FAIL → `CRITICAL` priority
- Compliance FLAG → `HIGH` priority
- Pricing low confidence → `NORMAL` priority (unless customer deadline < 48h → `HIGH`)
- Final proposal → `NORMAL` priority

### SLA Enforcement

If SLA deadline passes without decision:

1. Send reminder notification (Power Automate)
2. After 1 additional hour: escalate to next-level reviewer
3. After 2 additional hours: escalate to department head
4. After 4 additional hours: auto-flag workflow as `ESCALATED` with reason `SLA_BREACH`

### Reviewer Authentication

- Reviewer must be authenticated via SSO (Azure AD)
- `reviewer_id` must match an authorized reviewer for the gate type
- Role-based access:
  - Compliance gates → `role:regulatory_reviewer` or `role:regulatory_manager`
  - Pricing gates → `role:pricing_analyst` or `role:pricing_manager`
  - Final proposal → `role:sales_manager` or `role:sales_director`

### Review Payload Requirements

Every HITL request must include:

- Full context: the agent's output that triggered the gate
- Decision options: exactly what the reviewer can do (approve, reject, revise, escalate)
- Supporting evidence: the data the agent used (formula details, compliance citations, pricing rationale)
- No data entry required from reviewers for approve/reject — one-click where possible

---

## 16. Audit & Observability

### Audit Trail Structure

Every event in the system produces an immutable audit log entry.

```json
{
  "audit_id": "UUID",
  "workflow_id": "string",
  "timestamp": "ISO 8601",
  "event_type": "STATE_TRANSITION|AGENT_INVOCATION|AGENT_RESPONSE|HITL_REQUEST|HITL_DECISION|ERROR|RETRY|ESCALATION",
  "actor": {
    "type": "AGENT|HUMAN|SYSTEM",
    "id": "string",
    "role": "string"
  },
  "details": {},
  "previous_state": "string|null",
  "new_state": "string|null",
  "data_hash": "SHA-256 of payload"
}
```

### Audit Rules

- Append-only. No updates. No deletes.
- Every state transition must produce an audit entry before the transition executes
- Every agent invocation and response must be logged
- Every HITL request and decision must be logged with reviewer identity
- Every error and retry must be logged
- Payload hashes ensure tamper detection
- Audit storage: Azure Monitor + cold storage (Azure Blob, 7-year retention for compliance)

### Observability Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| Metrics | Azure Monitor | Workflow throughput, agent latency, error rates, SLA compliance |
| Traces | Azure Application Insights | End-to-end workflow trace, agent-to-agent correlation |
| Logs | Azure Monitor Logs | Structured JSON logs, audit entries |
| Alerts | Azure Monitor Alerts | SLA breach, circuit breaker trip, error rate spike |
| Dashboards | Power BI / Grafana | Operational dashboard for workflow status, reviewer queue depth |

### Key Metrics

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| Workflow completion rate | > 85% | < 70% over 1 hour |
| Mean workflow duration (no HITL) | < 5 minutes | > 15 minutes |
| Mean workflow duration (with HITL) | < 12 hours | > 24 hours |
| Agent error rate (per agent) | < 2% | > 5% over 30 minutes |
| HITL SLA compliance | > 95% | < 85% over 24 hours |
| Formula search latency (p95) | < 3 seconds | > 10 seconds |
| Pricing model latency (p95) | < 2 seconds | > 5 seconds |
| Compliance check latency (p95) | < 5 seconds | > 15 seconds |
| Audit log write failure | 0% | > 0% |

### Tracing

Every workflow gets a single `trace_id`.

Every agent invocation gets a `span_id` under that trace.

```
trace_id: wf_20260424_001
  ├── span: brief_ingestion  [120ms]
  ├── span: formula_search   [2400ms]
  │   └── span: azure_ai_search_call [1800ms]
  ├── span: compliance_check [3100ms]
  │   └── span: regulatory_kb_lookup [2200ms]
  ├── span: hitl_compliance_review [7200000ms]  (2 hours)
  ├── span: pricing          [1500ms]
  │   ├── span: databricks_feature_fetch [400ms]
  │   └── span: pricing_model_call [900ms]
  └── span: proposal_generation [4500ms]
      └── span: template_render [3000ms]
```

---

## 17. Security & Access Control

### Authentication

| Component | Auth Method |
|-----------|-------------|
| Workflow initiation | Azure AD SSO via SAP CX |
| Agent-to-tool communication | Managed Identity (Azure) |
| HITL reviewer access | Azure AD SSO + role-based |
| API endpoints (Databricks, AI Search) | Service principal + key vault |
| Audit log access | Read-only RBAC, no delete permission for any role |

### Authorization Matrix

| Role | Initiate Workflow | View Workflow | Review Compliance | Review Pricing | Approve Proposal | Admin Settings |
|------|:-:|:-:|:-:|:-:|:-:|:-:|
| Sales Rep | Yes | Own | No | No | No | No |
| Sales Manager | Yes | Team | No | No | Yes | No |
| Sales Director | Yes | All | No | No | Yes | No |
| Regulatory Reviewer | No | Assigned | Yes | No | No | No |
| Regulatory Manager | No | All Compliance | Yes | No | No | No |
| Pricing Analyst | No | Assigned | No | Yes | No | No |
| Pricing Manager | No | All Pricing | No | Yes | No | No |
| System Admin | No | All | No | No | No | Yes |
| Audit | No | All (read-only) | No | No | No | No |

### Data Classification

| Data Type | Classification | Handling |
|-----------|---------------|----------|
| Customer briefs | Confidential | Encrypted at rest and in transit |
| Formula details | Highly Confidential | Access logged, no export without approval |
| Pricing models | Confidential | Model weights never exposed to agents — inference only |
| Regulatory data | Internal | Source citations only — full regulation text stays in KB |
| Proposals | Confidential | Watermarked draft until final approval |
| Audit logs | Internal | Immutable, 7-year retention |

### Secrets Management

- All API keys, connection strings, and credentials stored in Azure Key Vault
- No secrets in agent configurations, environment variables, or code
- Key rotation: 90-day automatic rotation for service principals
- Agent configurations reference Key Vault secret URIs, never raw values

### Network Security

- All agent-to-tool communication over private endpoints (Azure Private Link)
- No public internet egress from agent runtime
- Tool layer endpoints behind API Management with rate limiting
- WAF in front of any HTTP-exposed review UI

---

## 18. Deployment Architecture

### Environment Tiers

| Environment | Purpose | Data | Agent Behavior |
|-------------|---------|------|---------------|
| `dev` | Development & unit testing | Synthetic | All HITL gates auto-approved |
| `staging` | Integration testing & UAT | Anonymized production subset | HITL gates active, test reviewers |
| `production` | Live workflows | Real | Full governance enforced |

### Infrastructure

```
                    ┌─────────────────────────────────┐
                    │          SAP CX                  │
                    │     (Brief Origination)          │
                    └──────────┬──────────────────────┘
                               │
                    ┌──────────▼──────────────────────┐
                    │     API Gateway / APIM           │
                    │  (Auth, Rate Limiting, Routing)  │
                    └──────────┬──────────────────────┘
                               │
                    ┌──────────▼──────────────────────┐
                    │     Orchestrator Service         │
                    │  (State Machine + Agent Router)  │
                    │  Azure Container Apps / AKS      │
                    └──────────┬──────────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
   ┌──────▼──────┐   ┌────────▼──────┐   ┌────────▼──────┐
   │ Agent Pool   │   │  Tool Layer   │   │ Review UI     │
   │ (Containers) │   │  (APIs/SDKs)  │   │ (Web App)     │
   └──────┬──────┘   └────────┬──────┘   └───────────────┘
          │                    │
          │          ┌─────────┼──────────┐
          │          │         │          │
          │    ┌─────▼──┐ ┌───▼────┐ ┌───▼──────┐
          │    │Azure AI│ │Databr. │ │Reg. KB   │
          │    │Search  │ │        │ │(RAG)     │
          │    └────────┘ └────────┘ └──────────┘
          │
   ┌──────▼──────────────────────────────────┐
   │         Azure Monitor + Log Analytics    │
   │     (Audit Trail, Metrics, Alerting)     │
   └──────────────────────────────────────────┘
```

### Agent Runtime

- Each specialist agent runs in an isolated container
- No shared state between agent containers — all state lives in the Orchestrator
- Agent containers are stateless and horizontally scalable
- Container images are versioned and pinned — no `latest` tags

### Deployment Pipeline

```
Code Commit
  → Schema validation (JSON schemas for all agent I/O)
  → Unit tests (agent logic)
  → Integration tests (agent + mock tools)
  → Staging deployment
  → UAT (human testers run sample workflows)
  → Production deployment (blue-green)
  → Smoke test (synthetic workflow end-to-end)
  → Monitor for 30 minutes
  → Rollback if error rate > baseline + 2%
```

### Scaling

| Component | Strategy | Min | Max |
|-----------|----------|-----|-----|
| Orchestrator | Horizontal auto-scale | 2 | 10 |
| Brief Ingestion Agent | Per-request | 1 | 5 |
| Formula Search Agent | Per-request | 1 | 5 |
| Regulatory Compliance Agent | Per-request | 1 | 5 |
| Pricing Agent | Per-request | 1 | 5 |
| Proposal Generation Agent | Per-request | 1 | 3 |
| Review UI | Horizontal | 2 | 5 |

---

## 19. Testing Strategy

### Test Layers

| Layer | What | How | Automation |
|-------|------|-----|------------|
| Unit | Individual agent logic | Mock tool responses, validate output schemas | CI — every commit |
| Schema | All agent I/O contracts | JSON Schema validation against sample payloads | CI — every commit |
| Integration | Agent + real tools (sandbox) | End-to-end with sandbox tool endpoints | CI — every PR |
| Workflow | Full state machine traversal | Synthetic briefs through all happy + error paths | Nightly |
| HITL Simulation | Review gate behavior | Simulated reviewer actions (approve, reject, revise) | Weekly |
| Regression | Formula search quality | Known brief → expected formula match | Nightly |
| Performance | Latency and throughput | Load test with concurrent synthetic workflows | Weekly |
| Compliance | Regulatory rule coverage | Known flagged ingredients → expected findings | On regulatory KB update |
| Chaos | Failure recovery | Kill agent mid-execution, drop tool connections | Monthly |

### Test Data Requirements

| Data Set | Source | Refresh |
|----------|--------|---------|
| Synthetic briefs (50+) | Generated from historical brief structure | Quarterly |
| Known formula matches | Curated by perfumers, frozen baseline | On portfolio update |
| Flagged ingredient list | From regulatory team | On regulation change |
| Price validation set | Historical pricing decisions | Monthly |
| Edge case briefs | Manual: missing fields, boundary budgets, unusual regions | Ad hoc |

### Acceptance Criteria

Before any production deployment:

- [ ] All agent unit tests pass
- [ ] All schema validation tests pass
- [ ] Full happy-path workflow completes end-to-end in staging
- [ ] All three HITL gates trigger correctly
- [ ] HITL approve, reject, and revise flows work
- [ ] €50K threshold gate correctly routes to manual
- [ ] Compliance FLAG correctly pauses workflow
- [ ] Pricing confidence < 0.7 correctly pauses workflow
- [ ] Audit trail contains entries for every state transition
- [ ] No schema mismatches in agent outputs
- [ ] Performance: p95 end-to-end < 5 minutes (excluding HITL wait)
- [ ] Rollback tested and verified

---

## 20. Performance Requirements

### Latency SLAs (Excluding HITL Wait Time)

| Workflow Segment | Target (p50) | Target (p95) | Hard Limit |
|-----------------|:---:|:---:|:---:|
| Brief Ingestion | 500ms | 2s | 10s |
| Formula Search | 1.5s | 3s | 15s |
| Regulatory Compliance | 2s | 5s | 20s |
| Pricing | 1s | 2s | 10s |
| Proposal Generation | 2s | 5s | 30s |
| **Full workflow (no HITL)** | **7s** | **17s** | **60s** |

### Throughput

| Metric | Target |
|--------|--------|
| Concurrent workflows | 50 |
| Workflows per hour (peak) | 200 |
| Workflows per day (steady state) | 500 |

### Availability

| Component | Target |
|-----------|--------|
| Orchestrator | 99.9% |
| Agent runtime | 99.5% per agent |
| Tool layer (aggregate) | 99.5% |
| Review UI | 99.5% |
| Audit logging | 99.99% (audit must never drop) |

---

## 21. Compliance & Regulatory Alignment

### Applicable Frameworks

| Framework | Relevance |
|-----------|-----------|
| IFRA (International Fragrance Association) | Ingredient restrictions, concentration limits, labeling |
| EU Cosmetics Regulation (EC 1223/2009) | Product safety, prohibited substances, market access |
| REACH (EC 1907/2006) | Chemical registration, substance authorization |
| EU AI Act (2024/1776) | Transparency, human oversight, risk classification |
| GDPR | Customer data in briefs, reviewer identity |

### EU AI Act Considerations

This system likely falls under "limited risk" classification:

- Not a high-risk AI system (does not make autonomous decisions — all business-critical decisions require HITL)
- Transparency requirements apply: users must know they are interacting with AI-generated outputs
- Mandatory human oversight is already designed in (HITL gates)
- Record-keeping requirements → satisfied by audit trail

Actions required:

- [ ] Label all AI-generated content in proposals (formula recommendations, pricing rationale)
- [ ] Maintain technical documentation of system capabilities and limitations
- [ ] Ensure human reviewers understand they are reviewing AI-generated outputs
- [ ] Document model versions used for each workflow (already in audit trail via `model_version`)

### GDPR Considerations

- Customer names and contact details in briefs → personal data
- Reviewer identities in HITL events → personal data
- Data minimization: agents only receive the fields they need — no full brief forwarded to pricing agent
- Right to erasure: workflow data can be anonymized after business retention period (separate from audit trail retention)
- Data processing agreements required with: Azure (infrastructure), Databricks (pricing model), any third-party tool endpoint

---

## 22. Rollout Plan

### Phase 0 — Foundation (Weeks 1–4)

- [ ] Finalize all agent I/O schemas
- [ ] Deploy Orchestrator with state machine (no specialist agents yet — stub responses)
- [ ] Deploy audit logging pipeline
- [ ] Set up dev and staging environments
- [ ] Build schema validation test suite

### Phase 1 — Brief Ingestion (Weeks 5–6)

- [ ] Deploy Brief Ingestion Agent
- [ ] Connect to SAP CX sandbox
- [ ] Validate against 50 synthetic briefs
- [ ] Confirm €50K threshold gate works
- [ ] Confirm schema output compliance

### Phase 2 — Formula Search (Weeks 7–9)

- [ ] Deploy Formula Search Agent
- [ ] Connect to Azure AI Search (sandbox index)
- [ ] Validate against curated formula match baseline
- [ ] Confirm fallback detection works
- [ ] Performance test: p95 < 3s

### Phase 3 — Regulatory Compliance (Weeks 10–12)

- [ ] Deploy Regulatory Compliance Agent
- [ ] Connect to Regulatory KB (RAG)
- [ ] Validate against known flagged ingredient set
- [ ] Deploy Compliance Review Queue
- [ ] Confirm HITL gate triggers and resumes correctly
- [ ] Run compliance regression suite

### Phase 4 — Pricing (Weeks 13–14)

- [ ] Deploy Pricing Agent
- [ ] Connect to Databricks feature store + pricing model endpoint
- [ ] Validate against historical pricing decisions
- [ ] Deploy Pricing Review Queue
- [ ] Confirm HITL gate triggers for confidence < 0.7

### Phase 5 — Proposal Generation (Weeks 15–16)

- [ ] Deploy Proposal Generation Agent
- [ ] Connect to template rendering service
- [ ] Deploy Final Approval Queue
- [ ] End-to-end workflow test (all 5 agents + all 3 HITL gates)
- [ ] Generate 20 complete proposals for UAT review

### Phase 6 — UAT & Hardening (Weeks 17–19)

- [ ] User acceptance testing with sales team
- [ ] Reviewer training for all three HITL queues
- [ ] Performance load testing (50 concurrent workflows)
- [ ] Chaos testing (agent failure, tool failure, network partition)
- [ ] Security review
- [ ] Compliance sign-off

### Phase 7 — Production Launch (Week 20)

- [ ] Blue-green deployment to production
- [ ] Shadow mode: run alongside manual process for 2 weeks
- [ ] Compare AI workflow outputs against manual process outputs
- [ ] Monitor error rates, latency, HITL SLA compliance
- [ ] Go-live decision by stakeholders

### Phase 8 — Post-Launch (Weeks 21–24)

- [ ] Monitor and tune
- [ ] Collect reviewer feedback on HITL UX
- [ ] Measure: workflow completion rate, time savings, accuracy vs. manual
- [ ] Address any formula search quality issues
- [ ] Plan for UiPath integration (submission dispatch)
- [ ] Plan for Power Automate integration (notifications)

---

## 23. Risk Register

| Risk | Severity | Likelihood | Mitigation |
|------|----------|------------|------------|
| Formula search returns poor matches | High | Medium | Human escalation gate; curated baseline regression tests; match_score threshold |
| Regulatory KB out of date | Critical | Low | Versioned KB with update timestamp; alert if KB > 30 days stale |
| Pricing model drift | High | Medium | MLflow model versioning; confidence scoring; HITL gate on low confidence |
| HITL reviewer SLA breach | Medium | Medium | Escalation ladder; dashboard alerts; reviewer load balancing |
| SAP CX brief format changes | Medium | Low | Schema validation catches unknown fields; integration test on SAP sandbox |
| Agent hallucination (compliance) | Critical | Low | Temperature 0.0; RAG-only citations; no inferred conclusions rule; human review gate |
| Agent hallucination (pricing) | High | Low | Pricing model is deterministic endpoint — agent only formats, doesn't calculate |
| Data breach (customer briefs) | Critical | Very Low | Encryption, private endpoints, RBAC, audit logging, no public egress |
| Tool endpoint outage (Azure AI Search) | High | Low | Circuit breaker; retry policy; human escalation fallback |
| Orchestrator failure | Critical | Very Low | Persisted state; crash recovery from last checkpoint; multi-instance deployment |
| Schema version mismatch | Medium | Medium | Schema versioning; validation before accept; deployment pipeline checks |
| Workflow volume spike | Medium | Low | Auto-scaling; queue-based architecture; rate limiting at API gateway |
| EU AI Act non-compliance | High | Low | AI content labeling; human oversight; technical documentation; legal review |

---

## 24. Success Metrics

### Efficiency

| Metric | Current (Manual) | Target (Automated) |
|--------|:-:|:-:|
| Brief-to-proposal turnaround | 3–5 business days | < 4 hours (excluding HITL) |
| Manual touchpoints per workflow | 8–12 | 1–3 (HITL gates only) |
| Proposals generated per day per person | 2–3 | 15–20 (with human review) |

### Quality

| Metric | Target |
|--------|--------|
| Formula match acceptance rate (by perfumer review) | > 80% |
| Compliance finding accuracy (vs. manual review) | > 95% |
| Pricing recommendation within ±5% of manual | > 90% |
| Proposal completeness (no missing sections) | > 98% |

### Operational

| Metric | Target |
|--------|--------|
| Workflow completion rate | > 85% |
| HITL SLA compliance | > 95% |
| Agent error rate (per agent) | < 2% |
| System availability | > 99.5% |
| Audit trail integrity (zero gaps) | 100% |

### Business

| Metric | Target (6 months post-launch) |
|--------|-------------------------------|
| Sub-€50K opportunity coverage | 70% of volume through automated workflow |
| Time savings (FTE hours per month) | 120+ hours recaptured |
| Customer response time improvement | 50% faster vs. manual baseline |
| Revenue impact (faster proposals → higher win rate) | Measure after 6 months |

---

## 25. Glossary

| Term | Definition |
|------|------------|
| **Brief** | Customer request document specifying fragrance requirements, budget, timeline, and target market |
| **Formula** | A specific fragrance composition with defined ingredients, concentrations, and cost |
| **HITL** | Human-in-the-Loop — mandatory human review and approval gate |
| **IFRA** | International Fragrance Association — sets ingredient usage standards |
| **REACH** | Registration, Evaluation, Authorisation and Restriction of Chemicals (EU) |
| **RAG** | Retrieval-Augmented Generation — grounding LLM responses in retrieved source documents |
| **Orchestrator** | The single master agent that controls workflow execution and state |
| **Specialist Agent** | A domain-specific agent that performs one task (ingestion, search, compliance, pricing, proposal) |
| **DLQ** | Dead Letter Queue — holds failed workflows for manual review |
| **Circuit Breaker** | Pattern that stops calling a failing dependency after repeated failures |
| **SLA** | Service Level Agreement — maximum acceptable time for a step or review |
| **Gate** | A checkpoint where workflow execution pauses for validation or approval |

---

## 26. Appendix A — Workflow Sequence Diagram

```
Sales Rep        SAP CX        Orchestrator     Brief Agent    Formula Agent   Compliance Agent   Pricing Agent   Proposal Agent   Reviewer
    │               │               │                │               │                │                │               │              │
    │──Create Brief─▶               │                │               │                │                │               │              │
    │               │──Webhook──────▶                │               │                │                │               │              │
    │               │               │──INITIATED────▶│               │                │                │               │              │
    │               │               │                │               │                │                │               │              │
    │               │               │◀──brief_json───│               │                │                │               │              │
    │               │               │                                │                │                │               │              │
    │               │               │──brief_json───────────────────▶│                │                │               │              │
    │               │               │                                │                │                │               │              │
    │               │               │◀──formula_selection────────────│                │                │               │              │
    │               │               │                                                 │                │               │              │
    │               │               │──formula + region──────────────────────────────▶│                │               │              │
    │               │               │                                                 │                │               │              │
    │               │               │◀──compliance_output─────────────────────────────│                │               │              │
    │               │               │                                                                  │               │              │
    │               │               │  [If FLAG: HITL]                                                 │               │              │
    │               │               │──review_request─────────────────────────────────────────────────────────────────▶│              │
    │               │               │◀──review_decision───────────────────────────────────────────────────────────────│              │
    │               │               │                                                                  │               │              │
    │               │               │──pricing_request────────────────────────────────────────────────▶│               │              │
    │               │               │                                                                  │               │              │
    │               │               │◀──pricing_output─────────────────────────────────────────────────│               │              │
    │               │               │                                                                                  │              │
    │               │               │──all_outputs────────────────────────────────────────────────────────────────────▶│              │
    │               │               │                                                                                  │              │
    │               │               │◀──proposal──────────────────────────────────────────────────────────────────────│              │
    │               │               │                                                                                                │
    │               │               │──final_review_request────────────────────────────────────────────────────────────────────────▶│
    │               │               │◀──approval───────────────────────────────────────────────────────────────────────────────────│
    │               │               │                │               │                │                │               │              │
    │◀──COMPLETED───│◀──────────────│                │               │                │                │               │              │
    │               │               │                │               │                │                │               │              │
```

---

## 27. Appendix B — Configuration Reference

### Orchestrator Configuration

```json
{
  "orchestrator": {
    "id": "orchestrator-v1",
    "environment": "production",
    "workflow": {
      "max_duration_hours": 72,
      "max_retries_per_step": 3,
      "state_persistence": "azure_cosmos_db",
      "dead_letter_queue": "azure_service_bus"
    },
    "agents": {
      "brief-ingestion": {
        "endpoint": "keyvault://agent-endpoints/brief-ingestion",
        "timeout_seconds": 60,
        "fallback": null
      },
      "formula-search": {
        "endpoint": "keyvault://agent-endpoints/formula-search",
        "timeout_seconds": 120,
        "fallback": "formula-search-v0"
      },
      "regulatory-compliance": {
        "endpoint": "keyvault://agent-endpoints/regulatory-compliance",
        "timeout_seconds": 120,
        "fallback": null
      },
      "pricing": {
        "endpoint": "keyvault://agent-endpoints/pricing",
        "timeout_seconds": 90,
        "fallback": null
      },
      "proposal-generation": {
        "endpoint": "keyvault://agent-endpoints/proposal-generation",
        "timeout_seconds": 120,
        "fallback": null
      }
    },
    "hitl": {
      "compliance_review_sla_hours": 4,
      "pricing_review_sla_hours": 2,
      "proposal_approval_sla_hours": 8,
      "escalation_intervals_hours": [1, 2, 4],
      "pricing_confidence_threshold": 0.7,
      "formula_match_score_minimum": 0.3
    },
    "circuit_breaker": {
      "failure_threshold": 5,
      "window_seconds": 600,
      "cooldown_seconds": 300
    },
    "observability": {
      "trace_sampling_rate": 1.0,
      "audit_log_destination": "azure_monitor",
      "metrics_destination": "azure_monitor",
      "alert_channels": ["teams_channel", "pagerduty"]
    }
  }
}
```

---

## 28. Appendix C — Decision Log

| # | Decision | Rationale | Date | Owner |
|---|----------|-----------|------|-------|
| 1 | Single Orchestrator pattern | Multi-orchestrator creates race conditions and audit gaps | — | Architecture |
| 2 | JSON-only inter-agent communication | Freeform text is unparseable, untestable, and unauditable | — | Architecture |
| 3 | Temperature 0.0 for compliance and pricing agents | Determinism is non-negotiable for regulatory and financial outputs | — | Architecture |
| 4 | Mandatory HITL on all proposals | Legal and business risk of auto-dispatched proposals is unacceptable | — | Legal / Sales |
| 5 | Azure-native infrastructure | Symrise existing Azure footprint; SAP CX integration available | — | Infrastructure |
| 6 | €50K threshold as hard gate | Sub-€50K opportunities are standardizable; above requires bespoke process | — | Business |
| 7 | 72-hour maximum workflow duration | Prevents zombie workflows; forces escalation for stuck HITL gates | — | Operations |
| 8 | Circuit breaker on tool endpoints | Prevents cascade failures when dependencies are down | — | Architecture |
| 9 | Audit log immutability and 7-year retention | EU regulatory requirement for chemical industry record-keeping | — | Compliance |
| 10 | Blue-green deployment with shadow mode | Risk mitigation — run alongside manual process before full cutover | — | Operations |

---

*End of document.*
