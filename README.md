# CareSync Health Network — Databricks Medallion Lakehouse & AI Analytics

End-to-end healthcare data engineering project for **CareSync Health Network**—covering Medallion architecture transformations (Bronze, Silver, Gold), governance with **Unity Catalog**, and BI/natural-language querying using **Azure Databricks**, **PySpark**, and **Delta Lake**.

> **Companion ADF Repository:** [CareSync ADF Ingestion & Orchestration]
## Medallion Pipeline Flow
- **`landing_to_bronze`:** Parameterized notebook that ingests raw data from ADLS Gen2 landing folders (both PostgreSQL extracts and external partner CSVs) into Bronze Delta tables.
- **`bronze_to_silver`:** Cleanses, standardizes, and deduplicates records into Silver Delta tables using metadata-driven write modes (`Full` overwrite, incremental `Merge` upserts, and `Append`).
- **`silver_to_gold`:** Builds business-ready Gold dimension and fact tables based on Source-to-Target Mapping (STTM) rules for reporting and analytics.

## Governance & Consumption
- **Unity Catalog:** Manages schemas, tables, and data access across the Bronze, Silver, and Gold layers.
- **Databricks AI/BI Dashboard & Genie:** Provides interactive healthcare dashboards and natural-language querying via a custom **Genie Agent** and **Genie One** for business users.
