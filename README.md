# Symrise Agentic Workflow System — Brief-to-Submission

Automates the end-to-end sub-€50K fragrance opportunity workflow from customer brief intake through formula matching, regulatory validation, pricing recommendation, proposal generation, and final submission — with mandatory human review gates, full auditability, and strict governance.

## Run

```bash
npx @open-gitagent/gitagent run -r https://github.com/jeremyyuAWS/symrise-workflow
```

## What It Can Do

- **Brief Ingestion** — Parses raw SAP CX briefs into structured validated JSON with €50K threshold gate
- **Formula Matching** — Hybrid vector + keyword search across the formula portfolio with ranked candidates
- **Regulatory Compliance** — Validates formulas against IFRA, EU Cosmetics (EC 1223/2009), and REACH with source citations
- **Pricing Recommendation** — ML-driven pricing with confidence scoring via Databricks/MLflow
- **Proposal Generation** — Assembles all outputs into submission-ready PDF/DOCX proposals
- **HITL Gates** — Mandatory human review for compliance flags, low-confidence pricing, and all final proposals
- **Workflow Orchestration** — Finite state machine with 15 states, crash recovery, and 72-hour max duration
- **Error Recovery** — Retry policies, fallback agents, circuit breakers, and dead letter queue
- **Audit Trail** — Immutable append-only logging of every event with SHA-256 tamper detection
- **Schema Validation** — Strict JSON schema enforcement on all inter-agent communication

## Structure

```
symrise-workflow/
├── agent.yaml                          # Orchestrator configuration
├── SOUL.md                             # Orchestrator identity
├── RULES.md                            # Orchestrator rules + HITL gate definitions
├── PRD.md                              # Full product requirements document
├── README.md
├── agents/
│   ├── brief-ingestion/                # Agent 1 — Brief parsing + validation
│   │   ├── agent.yaml
│   │   ├── SOUL.md
│   │   └── RULES.md
│   ├── formula-search/                 # Agent 2 — Hybrid retrieval + ranking
│   │   ├── agent.yaml
│   │   ├── SOUL.md
│   │   └── RULES.md
│   ├── regulatory-compliance/          # Agent 3 — IFRA/EU/REACH validation
│   │   ├── agent.yaml
│   │   ├── SOUL.md
│   │   └── RULES.md
│   ├── pricing/                        # Agent 4 — ML pricing + confidence
│   │   ├── agent.yaml
│   │   ├── SOUL.md
│   │   └── RULES.md
│   └── proposal-generation/            # Agent 5 — Document assembly
│       ├── agent.yaml
│       ├── SOUL.md
│       └── RULES.md
├── skills/
│   ├── brief-intake/SKILL.md           # Step 1 orchestration
│   ├── formula-matching/SKILL.md       # Step 2 orchestration
│   ├── compliance-check/SKILL.md       # Step 3 orchestration
│   ├── pricing-recommendation/SKILL.md # Step 4 orchestration
│   ├── proposal-assembly/SKILL.md      # Step 5 orchestration
│   ├── workflow-orchestration/SKILL.md # State machine management
│   ├── hitl-gate-management/SKILL.md   # Review queue + SLA enforcement
│   ├── error-recovery/SKILL.md         # Retry, fallback, circuit breaker
│   ├── audit-logging/SKILL.md          # Immutable audit trail
│   └── schema-validation/SKILL.md      # JSON schema enforcement
├── tools/
│   ├── sap-cx-brief-fetch.yaml         # SAP CX brief retrieval
│   ├── azure-ai-search.yaml            # Formula vector search
│   ├── databricks-pricing.yaml         # Pricing model endpoint
│   ├── regulatory-kb-lookup.yaml       # Regulatory RAG retrieval
│   ├── mlflow-model-registry.yaml      # Model version management
│   ├── proposal-template-render.yaml   # Document rendering
│   └── audit-logger.yaml               # Audit log writer
├── knowledge/
│   ├── index.yaml                      # Knowledge base index
│   ├── regulatory-frameworks.md        # IFRA, EU Cosmetics, REACH reference
│   ├── workflow-schemas.md             # Canonical JSON schemas
│   ├── pricing-model-reference.md      # Pricing model documentation
│   ├── proposal-template-guide.md      # Proposal structure + formatting
│   └── sap-cx-integration.md           # SAP CX field mappings + API details
├── hooks/
│   ├── on-workflow-start.md            # Session initialization
│   ├── on-step-complete.md             # Post-agent validation + state update
│   ├── on-hitl-gate.md                 # Review request routing
│   ├── on-hitl-decision.md             # Review decision processing
│   ├── on-agent-error.md               # Error classification + recovery
│   └── on-workflow-complete.md         # Terminal state handling
├── compliance/
│   ├── audit-policy.md                 # Audit immutability + retention policy
│   ├── data-classification.md          # Data classification + agent minimization
│   └── ai-transparency.md             # EU AI Act compliance
└── workflows/
    └── brief-to-submission.md          # Full workflow definition + sequence
```

## Architecture

```
User Input (SAP CX)
       │
  Orchestrator Agent
       │
  ┌────┴────────────────────────────┐
  │ Brief Ingestion Agent           │
  │ Formula Search Agent            │
  │ Regulatory Compliance Agent     │
  │ Pricing Agent                   │
  │ Proposal Generation Agent       │
  └────┬────────────────────────────┘
       │
  Human Review Gates (3)
       │
  Final Proposal Output
```

## Built with

[gitagent](https://github.com/open-gitagent/gitagent) — a git-native, framework-agnostic open standard for AI agents.
