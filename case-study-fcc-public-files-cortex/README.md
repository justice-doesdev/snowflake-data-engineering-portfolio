# Public Records Intelligence with Snowflake Cortex

A Snowflake SQL reference implementation for turning scanned FCC public inspection filings into structured analytical data.

**Status: incomplete reference implementation.** The repository provides reviewable SQL and an architecture for document processing. It does not include evidence of a successful end-to-end deployment, a hosted application, a completed accuracy benchmark, or measured processing costs. Review the implementation boundaries below before running it.

## Business problem

Scanned filings contain useful facts in inconsistent layouts. A useful data product must preserve document identity, distinguish document types, extract fields, and check the results before publishing them. Agreement forms, media orders, and invoices need different validation expectations.

This project is the document-AI example in my [data and AI systems portfolio](https://github.com/justice-doesdev/snowflake-data-engineering-portfolio). The public code is a reference for reviewing engineering decisions, not a copy of an employer deployment.

## Architecture and stack

Snowflake hosts the intended workflow: Python/Snowpark procedures retrieve files through restricted external access, Cortex functions parse and classify documents, SQL procedures extract fields, and views apply quality rules. Snowflake tasks define the scheduled sequence.

```mermaid
flowchart LR
    A[FCC public metadata] --> B[Filing catalog]
    B --> C[Download log and PDF stage]
    C --> D[Cortex layout parsing]
    D --> E[Document classification]
    E --> F[Order extraction]
    F -. Spot insertion still required .-> G[Spot table]
    G --> H[Quality exception and clean views]
```

The database has three schemas: `RAW` for source catalog and files, `PARSED` for layout and classification, and `ANALYTICS` for extracted records and views. The diagram distinguishes the intended data flow from the missing spot-population step.

## What is implemented

| File | Present in the code | Remaining boundary |
|---|---|---|
| [01_setup.sql](sql/01_setup.sql) | Database, schemas, stage, warehouse, network rule, integration, download log | Deployment privileges, grants, costs, and account compatibility require validation |
| [02_catalog.sql](sql/02_catalog.sql) | Station lookup, folder traversal, filing-catalog inserts | Catalog writes append; repeat-run deduplication and current endpoint behavior need validation |
| [03_download.sql](sql/03_download.sql) | PDF signature check, SHA-256 logging, skip for an existing successful file ID | A stored checksum is not a remote-change check; retries and changed-file handling need work |
| [04_parse.sql](sql/04_parse.sql) | Cortex layout parsing and parse-error field | Live function behavior and retry/error coverage have not been verified here |
| [05_extract.sql](sql/05_extract.sql) | Classification, ORDERS and SPOTS tables, order-level extraction procedure | The prompt requests spots, but the procedure never inserts them into SPOTS |
| [06_quality.sql](sql/06_quality.sql) | Named spot exceptions, filtered views, daily document/page counts | Null completeness, date ordering, identity handling, and broader reconciliation need strengthening |
| [07_schedule.sql](sql/07_schedule.sql) | Dependent catalog, download, parse, and extraction tasks | Station configuration and task failure/recovery behavior need deployment testing |

The quality views are a starting point. They do not establish that every invalid row is excluded. In particular, the clean-order view checks only for a non-null flight start, and missing spot values can evade some predicates.

## Design decisions

| Decision | Purpose | Tradeoff |
|---|---|---|
| Restricted FCC hostname egress | Limit outbound retrieval scope | API responses, redirects, and host coverage still need validation |
| Preserve document identity and download outcomes | Support traceability and recovery | Logs alone do not establish complete idempotency |
| Classify documents before extraction | Apply expectations that match the document type | Classification adds model uncertainty |
| Separate exceptions from published views | Make bad or incomplete results reviewable | Publication safety depends on complete validation rules |
| Keep orchestration in Snowflake | Reduce the number of runtime components | Account permissions, task semantics, and telemetry remain operational responsibilities |

## Accuracy, cost, and production evidence

No accuracy percentage or cost-per-document result is claimed. A defensible benchmark needs an annotated public corpus, field-level scoring by document type, retained error cases, and a reproducible scoring command.

`ANALYTICS.PROCESSING_COST` currently counts documents and pages by day. It contains no credit or currency consumption, so it cannot support a measured monetary cost claim.

The task graph expresses dependencies; it does not implement a general guarantee that failures cannot block downstream processing. Error isolation, retries, and partial-run recovery need explicit validation.

## Review and completion order

1. Read the numbered SQL files without executing them.
2. Validate FCC endpoints, Snowflake function signatures, model availability, and grants in an isolated account.
3. Deduplicate catalog writes and define changed-file and retry behavior.
4. Persist extracted spot rows and connect them to their source documents.
5. Complete document-specific validation, including required fields, nulls, date order, and arithmetic.
6. Configure the station without relying on an interactive session variable in scheduled execution.
7. Run a small public corpus manually before enabling scheduled tasks.
8. Publish reproducible accuracy results, usage attribution, run outcomes, and recovery evidence.

These steps can create Snowflake objects, use external access, and incur compute/model charges. The repository does not provide a verified one-command demo.

## What this showcases

The engineering story is the path from messy source documents to a governed data product: source discovery, AI interpretation, deterministic validation, exception review, and operational ownership. Business impact should be demonstrated with a verified run and approved evidence before assigning production scale or measured savings.

## Public-data and confidentiality boundary

Use public FCC filings or synthetic fixtures in demonstrations. Do not add employer code, internal object names, account details, business strategy, private logs, or production screenshots. A reference implementation and any separately described enterprise experience must retain their distinct implementation status.
