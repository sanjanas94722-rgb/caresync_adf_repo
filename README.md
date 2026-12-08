# CareSync Health Network — ADF Ingestion & Orchestration

Metadata-driven ingestion and orchestration layer for the **CareSync Health Network** Azure Data Engineering project.

> **Companion Repository (Medallion Lakehouse & BI):** [Databricks Medallion Repo](https://github.com/<your-username>/<your-databricks-repo>)

## What This Repo Covers
- **Metadata-Driven Ingestion:** Azure Data Factory pipelines reading active source mappings from Azure SQL (`control.table_config`) for PostgreSQL and ADLS Gen2 CSV sources.
- **Incremental & Full Loads:** Watermark tracking (`watermark` table) and run-level logging (`audit_log` table).
- **Security & Alerting:** Secrets managed via Azure Key Vault / Managed Identity, plus Azure Logic Apps for summary email alerts.

## Architecture Flow

[Neon PostgreSQL / ADLS CSV] ──▶ [Azure Data Factory] ──▶ [ADLS Gen2 Landing]
                                         │
                        ┌────────────────┴────────────────┐
                 [Azure Key Vault]                  [Azure SQL DB]
                                                    (Config / Watermark / Audit)
                                                           │
                                                           ▼
                                                   [Azure Logic Apps]
