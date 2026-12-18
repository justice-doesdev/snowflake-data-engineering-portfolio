# Vince Justice — AI & Data Systems Engineering

[![Projects](https://img.shields.io/badge/projects-11-2563eb)](#projects)
[![Focus](https://img.shields.io/badge/focus-Snowflake%20%7C%20Cortex%20AI%20%7C%20Data%20Platforms-0ea5e9)](#about-this-portfolio)
[![Safety](https://img.shields.io/badge/data-synthetic%20%2B%20public%20records-16a34a)](docs/redaction-policy.md)

I design production-oriented data platforms and AI systems with an emphasis on architecture, observability, governance, operational controls, and maintainable handoffs. The Snowflake examples use synthetic names and data unless explicitly labeled as public-records work; they demonstrate reusable engineering patterns without disclosing employer systems.

> Reference implementations only. Review permissions, costs, thresholds, evaluation criteria, and operational controls before using any pattern in production.

## Selected showcase

Use these examples together: [Lighthouse](case-study-lighthouse/) for measured agentic operations, [Public Records Intelligence](case-study-fcc-public-files-cortex/) for document AI and validation, [ANI Mystique](https://github.com/justice-doesdev/ani-mystique-demo) for application code, and [Operational Intelligence](lab-ai-operational-intelligence/) for bounded agent design.

| Example | Verified repository contents | Implementation status |
|---|---|---|
| Lighthouse | Governed cross-account telemetry snapshot, operations console, scheduled per-user LLM analysis, evaluation controls, and measured before/after result | Implemented case study; advisory-only agent with human-approved changes |
| Public Records Intelligence | Numbered SQL for retrieval, parsing, order extraction, quality views, and task definitions | Incomplete reference: spot insertion and measured accuracy/cost evidence are absent |
| ANI Mystique | Python/Streamlit application, synthetic CSV, analytical context builder, optional Gemini integration, local fallback | Application demo; hosted production operation has not been verified |
| Operational Intelligence | Synthetic Python orchestrator, tool policy, semantic model, evaluation fixtures | Deterministic reference demo; live Cortex integration and action executor remain design work |

The public artifacts do not establish a shipped production service. Read each implementation's status before treating its architecture or intended outcomes as deployed behavior.

## Start Here

| If you want to see… | Start with | What it demonstrates |
|---|---|---|
| A measured agentic AI implementation | [Lighthouse](case-study-lighthouse/) | Governed telemetry, structured-data grounding, scheduled analysis, evaluation, human approval, measured cost reduction |
| AI systems architecture | [Operational Intelligence AI System](lab-ai-operational-intelligence/) | Cortex Analyst + Search, agent orchestration, tool boundaries, approval controls, evaluation |
| A working data + AI application | [ANI Mystique Demo](https://github.com/justice-doesdev/ani-mystique-demo) | Streamlit, Python, synthetic campaign analytics, optional LLM integration |
| Document AI over messy real documents | [FCC Public Files → Cortex](case-study-fcc-public-files-cortex/) | Cortex document parsing, classification before extraction, quality quarantine |
| Recent revenue-platform work | [Revenue Analytics Access Layer](case-study-revenue-access-layer/) | Metadata-driven view deployment, contracts, schema-drift controls |
| Recent orchestration work | [Task Orchestration Operations](case-study-task-orchestration-operations/) | Task-fleet lifecycle, run-state monitoring, failure response |
| Recent security and governance work | [Snowflake Platform Governance](case-study-snowflake-platform-governance/) | RBAC rollout, access review, network controls, auditability |
| Recent integration work | [Governed BI Integrations](case-study-governed-bi-integrations/) | Federation, controlled writeback, AI access boundaries |
| Cost visibility and ownership | [Snowflake Cost Observability](guide-snowflake-cost-observability/) | Usage attribution, anomaly flags, operational review |
| Reliable incremental pipelines | [ETL Job Hardening](guide-snowflake-etl-job-hardening/) | Streams/tasks pattern, idempotency, audit logging, recovery |
| Trustworthy analytical data | [Data Quality Reconciliation](guide-data-quality-reconciliation/) | Reconciliation checks, exception workflow, runbook design |
| Plain-language answers | [Portfolio FAQ](docs/faq.md) | Design choices, tradeoffs, safety, and how to review the work |

## Projects

### AI Systems Architecture

#### Lighthouse: From Platform Telemetry to Agentic Efficiency Guidance

A production-oriented case study in consolidating six accounts of platform telemetry into one governed nightly snapshot, then using a scheduled LLM agent to deliver evidence-grounded, per-user recommendations every morning.

The implementation reduced Lighthouse's own idle console compute from approximately **7.2 to 0.14 credits per day**—about a **98% reduction** across the measured before-and-after windows. The agent is advisory only: it retrieves structured snapshot data, follows a fixed output schema, and leaves every platform change to human review.

**Signals:** Snowflake telemetry · agentic AI · structured-data grounding · evaluation · prompt versioning · FinOps · RBAC · human-in-the-loop

[Explore the case study and full PDF →](case-study-lighthouse/)

#### Operational Intelligence AI System

A public-safe reference architecture for combining governed structured analytics, unstructured retrieval, agent orchestration, tool execution, approval gates, and observability inside a Snowflake-centered platform.

The design separates **reasoning from authority**: the AI layer can investigate, summarize, recommend, and prepare actions, while sensitive or state-changing operations remain bounded by explicit tools, least-privilege roles, policy checks, and human approval where appropriate.

**Signals:** Snowflake Cortex Analyst · Cortex Search · agents · semantic models · RAG · tool calling · human-in-the-loop · evaluation · auditability

[Explore the architecture lab →](lab-ai-operational-intelligence/)

### Selected Recent Work — Sanitized Case Studies

These case studies are grounded in recent Snowflake activity and rewritten with synthetic names, qualitative scale, and reusable patterns. They do not reproduce private SQL or internal architecture identifiers.

#### Revenue Analytics Access Layer

A metadata-driven approach for publishing a broad, consumer-friendly view surface over replicated revenue data, with deployment inventory and schema-contract checks to control the risk of projection-based compatibility views.

**Signals:** Snowflake SQL · metadata-driven DDL · information schema · schema evolution · release validation

[Explore the case study →](case-study-revenue-access-layer/)

#### Task Orchestration Operations

An operating model for a large Snowflake task estate, covering active-versus-suspended lifecycle, serverless and warehouse-backed execution, dependency graphs, skipped runs, failures, and auto-suspension.

**Signals:** Snowflake tasks · orchestration · reliability · failure monitoring · operational governance

[Explore the case study →](case-study-task-orchestration-operations/)

#### Snowflake Platform Governance

A practical governance rollout that treats roles, grants, user changes, network controls, and evidence exports as one observable operating process.

**Signals:** Snowflake RBAC · least privilege · network policy · access evidence · operational controls

[Explore the case study →](case-study-snowflake-platform-governance/)

#### Governed BI Integrations

A boundary-first design for cross-platform query access, controlled BI writeback, and optional AI features without turning an integration role into a general-purpose administrator.

**Signals:** federated analytics · BI writeback · AI enablement · RBAC · data contracts

[Explore the case study →](case-study-governed-bi-integrations/)

### Portfolio Labs

#### FCC Public Files → Structured Data with Snowflake Cortex

A reference implementation for classifying scanned public filings, extracting order fields, and applying SQL quality checks. The current procedure does not populate spot rows, and its validation, retry behavior, accuracy evaluation, and cost attribution need completion.

The code targets FCC public metadata and document endpoints. Successful live execution and production operation have not been verified in this public package.

**Signals:** Snowflake Cortex · document AI · OCR quality gates · classification · external access integration · task orchestration

[Explore the case study →](case-study-fcc-public-files-cortex/)

#### ANI Mystique Demo

A sanitized Streamlit application for exploring paid-media performance and asking natural-language questions. It runs without an API key through deterministic local analysis and can optionally use Gemini.

**Signals:** Python · Streamlit · data visualization · AI integration · graceful fallback · secret hygiene

[View repository →](https://github.com/justice-doesdev/ani-mystique-demo)

#### Snowflake Cost Observability

A synthetic pattern for attributing warehouse consumption, highlighting material changes, and turning findings into a repeatable review process.

**Signals:** Snowflake SQL · ACCOUNT_USAGE · FinOps · observability · operational ownership

[Explore the guide →](guide-snowflake-cost-observability/)

#### Snowflake ETL Job Hardening

A defensive incremental-load pattern using a stream, scheduled task, idempotent merge, and audit table.

**Signals:** Snowflake SQL · streams and tasks · reliability · recovery · auditability

[Explore the guide →](guide-snowflake-etl-job-hardening/)

#### Data Quality Reconciliation

A reconciliation framework that compares pipeline layers, records exceptions, and separates detection from response.

**Signals:** data quality · SQL · controls · incident triage · stakeholder communication

[Explore the guide →](guide-data-quality-reconciliation/)

## How I Think About Architecture

The recurring pattern across these projects is that production readiness is not just a matter of getting the happy path to work. I design around the questions that appear after launch:

- What can fail, and how will we know?
- What should retry automatically, and what should stop?
- Which identity or role is allowed to perform an action?
- What evidence exists after an automated or AI-assisted decision?
- How is schema drift detected before consumers break?
- What happens when model output is uncertain or unsupported?
- What requires human approval before state changes?
- How do cost, quality, and reliability remain visible over time?

That same operating model applies whether the system is a Snowflake task graph, an ingestion pipeline, a governed BI integration, or an AI agent using retrieval and tools.

## About This Portfolio

I build practical data platforms and AI systems with an emphasis on clear decisions, observable operations, bounded automation, and maintainable handoffs. These examples are intentionally small enough to review quickly while still showing how I reason about architecture, failure modes, tradeoffs, security, and production readiness.

Every Snowflake guide or case study includes most of the following:

- a problem statement and architecture view;
- synthetic, reviewable SQL or implementation patterns;
- design decisions and tradeoffs;
- failure modes and operational response;
- governance, security, or approval boundaries where relevant;
- an explicit sanitization statement.

## Repository Map

```text
.
├── profile/README.md                          # Draft for github.com/justice-doesdev
├── docs/faq.md                                # Portfolio-wide FAQ
├── docs/redaction-policy.md                   # Public-safety rules
├── lab-ai-operational-intelligence/           # AI systems architecture reference lab
├── case-study-lighthouse/                      # Measured agentic platform-efficiency case study
├── case-study-revenue-access-layer/           # Recent-work case study
├── case-study-task-orchestration-operations/  # Recent-work case study
├── case-study-snowflake-platform-governance/  # Recent-work case study
├── case-study-governed-bi-integrations/       # Recent-work case study
├── case-study-fcc-public-files-cortex/        # Cortex document-AI pipeline (public records)
├── guide-snowflake-cost-observability/        # Cost visibility lab
├── guide-snowflake-etl-job-hardening/         # Reliable incremental ETL lab
├── guide-data-quality-reconciliation/         # Data quality lab
└── scripts/audit_repo.sh                      # Local safety checks
```

## Using These Examples

1. Read the project README and choose the pattern that matches your use case.
2. Review the SQL and architecture assumptions before running anything.
3. Set your own roles, warehouses, thresholds, retention, evaluation criteria, and alerting rules.
4. Test in an isolated non-production environment.
5. Add monitoring, ownership, and approval controls appropriate to your organization.

## Safety

No real employer or customer code, names, data, credentials, account identifiers, costs, volumes, incidents, or screenshots belong in this repository. See the [redaction policy](docs/redaction-policy.md) and run `bash scripts/audit_repo.sh` before publishing.

## FAQ

The [portfolio FAQ](docs/faq.md) explains what is synthetic, why the projects are structured as guides, how the examples should be evaluated, and what I would add for a production deployment.
