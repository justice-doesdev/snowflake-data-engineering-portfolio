# Lighthouse: From Platform Telemetry to Agentic Efficiency Guidance

> Sanitized implementation case study covering platform observability, agentic analysis, evaluation, and human-governed operational improvement.

[Read the full case study PDF →](Lighthouse_Case_Study.pdf)

## Executive Summary

A multi-account data platform already recorded queries, logins, role activity, failures, and compute consumption, but the telemetry remained fragmented and difficult to act on. Lighthouse consolidated that evidence into a governed nightly snapshot, exposed it through a severity-coded operations console, and added a scheduled LLM agent that drafts evidence-grounded guidance for each active user.

The operating result was a shift from month-end cleanup to next-morning detection. Lighthouse also surfaced and helped eliminate its own idle console compute, reducing average consumption from approximately **7.2 to 0.14 credits per day**—about **98%** across a nine-day baseline and seven-day post-change window.

## Architecture

\`\`\`mermaid
flowchart TD
    A["Six platform accounts"] --> B["Nightly telemetry build"]
    B --> C["Governed snapshot tables"]
    C --> D["Lighthouse status console"]
    C --> E["Scheduled LLM analysis"]
    D --> F["Operator review"]
    E --> F
    F --> G["Human-approved changes"]
\`\`\`

The snapshot is the contract between collection, the console, and the agent. Every daytime read uses pre-aggregated evidence rather than repeatedly scanning raw usage history.

## What the Implementation Demonstrates

- cross-account telemetry consolidation for queries, logins, cost, access, failures, and configuration signals;
- a low-cost snapshot model that separates nightly collection from daytime analysis;
- severity-coded operational views that convert telemetry into a review queue;
- scheduled, per-user LLM analysis under a fixed output schema;
- recommendations tied to specific evidence, causes, and next actions;
- accuracy spot checks, false-positive tracking, prompt versioning, and usage monitoring;
- an advisory-only authority model in which the agent never changes the platform;
- a measured before-and-after optimization result rather than an unverified projection.

## Grounding Model

Lighthouse uses **structured-data grounding**. The agent retrieves the relevant per-user rows from governed snapshot tables and reasons only over that supplied evidence. It does **not** use embeddings or vector search.

That distinction is intentional: the source material is already structured telemetry, so direct retrieval provides clearer evidence, lower operational complexity, and more predictable cost. A document-heavy use case would require a different retrieval architecture.

## Agent Output Contract

Each finding follows a consistent structure:

| Field | Purpose |
|---|---|
| Severity | Prioritizes attention using a defined rubric |
| Evidence | Identifies the observed activity behind the finding |
| Interpretation | Explains why the pattern matters |
| Recommended action | Gives the user a specific next step |
| Confidence or limitation | Makes uncertainty visible instead of hiding it |

The agent observes, explains, and recommends. Operators remain accountable for validating findings and approving any change.

## Evaluation and Operations

Lighthouse treats the agent as a production component rather than a one-time prompt:

- daily evidence spot checks;
- logged false positives used to refine the rubric and prompt;
- versioned prompt and rubric changes;
- before-and-after comparisons on recent operating days;
- usage and cost monitoring;
- next-snapshot reconciliation after an approved change.

## Why This Case Study Matters

This project connects data engineering, database architecture, AI engineering, and operational governance in one working system. The AI layer is useful because the underlying telemetry, definitions, permissions, review process, and evaluation loop were designed together.

It also shows an important architectural choice: not every grounded AI system is a RAG pipeline. Retrieval should match the data. Structured operational evidence can be served directly, while unstructured policies, runbooks, or documents may call for semantic search and RAG.

## Guardrails

- read-only telemetry access;
- no business data copied into the analysis layer;
- least-privilege access to the governed snapshot;
- fixed output structure and evidence requirements;
- human review before any state-changing action;
- prompt, usage, cost, and quality monitoring.

## Sanitization Note

This public version removes employer and client identifiers, internal object names, account identifiers, credentials, user data, and proprietary implementation details. Counts and measured outcomes are included only where they are safe to share and useful for explaining the engineering result.
