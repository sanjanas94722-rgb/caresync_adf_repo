# CareSync Health Network — Azure Data Factory & Logic Apps

End-to-end healthcare data engineering project for **CareSync Health Network**—covering metadata-driven data ingestion, pipeline orchestration, watermark tracking, audit logging, and automated summary email alerts using **Azure Data Factory (`caresync-adf-project-2`)**, **Azure SQL Database**, **Azure Key Vault**, and **Azure Logic Apps (`caresync-logic-apps`)**[cite: 1, 7].

---

## Overview
This repository manages the ingestion, orchestration, and monitoring layer of the CareSync data platform[cite: 1, 7]. Instead of building hardcoded pipelines for every table, the framework reads table configurations dynamically from Azure SQL Database to ingest internal hospital records from **Neon PostgreSQL** and external partner files from **ADLS Gen2**, triggers downstream **Databricks** Medallion (Bronze → Silver → Gold) notebooks, logs run statuses in an audit table, and sends formatted HTML email reports via **Azure Logic Apps**[cite: 1, 4, 7].

---

## Tech Stack
- **Ingestion & Orchestration:** Azure Data Factory (`caresync-adf-project-2`)[cite: 1]
- **Data Sources:** Neon PostgreSQL & Azure Data Lake Storage Gen2 (CSV)
- **Control & Auditing:** Azure SQL Database (`table_config`, `watermark`, `audit_log`)
- **Security:** Azure Key Vault & Managed Identities
- **Alerting:** Azure Logic Apps (`caresync-logic-apps`)[cite: 7]
- **Version Control:** GitHub (`main` branch workflow)[cite: 1]

---

## ADF Pipelines

### 1. `pl_master` (Master Orchestrator)
- Executes **`pl_source_silver_main`** in parallel for both PostgreSQL and ADLS CSV sources[cite: 1].
- Triggers **`pl_silver_to_gold`** after both ingestion workflows complete[cite: 1].
- Calls **`pl_send_email`** at the end of the run to send a full execution summary[cite: 1].

### 2. `pl_source_silver_main` (Source-to-Silver Controller)
- **Parameters:** `source_system`, `adf_run_id`[cite: 5]
- Queries the metadata table via `Lookup` (`read_source_table_list`) to retrieve active tables for the specified source system[cite: 5].
- Iterates through each table inside a `ForEach` loop (`ingest_all_tables`), logs `In Progress` status, executes `pl_source_silver_inner`, and updates failure status if an error occurs[cite: 5].

### 3. `pl_source_silver_inner` (Dynamic Table Ingestion & Silver Worker)
- **Parameters:** `table_id`, `adf_run_id`[cite: 4]
- Reads table metadata (`read_table_details`) and evaluates load strategy (`Full` vs. `Incremental`) via `If Condition` (`check load type`)[cite: 4].
- Uses a `Switch` activity (`check_source_system`) to route ingestion between Neon PostgreSQL and ADLS CSV folders into the landing zone[cite: 4].
- Executes Databricks notebooks (`landing_to_bronze` and `bronze_to_silver`) sequentially, then updates watermark values and audit logs[cite: 4].

### 4. `pl_silver_to_gold` (Gold Layer Orchestrator)
- **Parameters:** `adf_run_id`[cite: 3]
- Reads active Gold-layer table configurations (`read_source_table_list`) and iterates through `ForEach` (`ingest_all_tables`) to run the Databricks `silver_to_gold` notebook while updating run status in the audit table[cite: 3].

### 5. `pl_send_email` (Alerting Pipeline)
- **Parameters:** `adf_run_id`[cite: 2]
- Queries the audit table for total failed counts (`check overall failed count`) and per-table statuses (`read all tables status`)[cite: 2].
- Builds HTML email components (subject, header, body, footer) using `Set variable` activities and triggers the Logic App HTTP endpoint via a `Web` activity (`send email`)[cite: 2].

---

## Azure Logic Apps Workflow (`caresync-logic-apps`)
- **Trigger:** `When an HTTP request is received` (invoked by `pl_send_email`)[cite: 2, 7]
- **Actions:** `Create HTML table` → `Compose` → `Send email (V2)` to deliver a formatted pipeline status summary to stakeholders[cite: 7].

---

