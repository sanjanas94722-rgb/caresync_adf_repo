# CareSync Health Network — Metadata-Driven Azure Data Factory Platform

> **End-to-End Healthcare Data Engineering Project (Ingestion, Orchestration & Alerting Layer)**  
> 🔗 **Companion Databricks Repository:** [CareSync Databricks Medallion Lakehouse](https://github.com/sanjanas94722-rgb/caresync_databricks_repo)

## 📌 Overview
This repository (`caresync_adf_repo`) houses the **Azure Data Factory (`caresync-adf-project-2`)** metadata-driven ingestion, orchestration, and automated alerting layer for **CareSync Health Network**. Designed without hardcoded table pipelines, it dynamically ingests internal clinical records from **Neon PostgreSQL** and external partner CSV files from **ADLS Gen2**, orchestrates **Azure Databricks** Medallion (Bronze → Silver → Gold) transformations, logs every execution in **Azure SQL Database**, and dispatches formatted HTML run summaries via **Azure Logic Apps**.

---

## 🏗️ End-to-End Architecture

![CareSync Architecture](assets/architecture.png)

### Core Technology Stack
- **Data Sources:** Neon PostgreSQL (`hospitals`, `doctors`, `patients`) & Azure Data Lake Storage Gen2 CSVs (`lab_results`, `insurance_providers`)
- **Orchestration & Ingestion:** Azure Data Factory (`caresync-adf-project-2` — Parameterized Pipelines, Lookup, ForEach, Switch, If Condition, Web & Databricks Notebook Activities)
- **Metadata & Auditing:** Azure SQL Database (`control.table_config`, `watermark`, `audit_log`)
- **Security:** Azure Key Vault & Managed Identities (zero hardcoded credentials)
- **Processing & Governance:** Azure Databricks (PySpark, Delta Lake) & Unity Catalog
- **Monitoring & Alerting:** Azure Logic Apps (`caresync-logic-apps` — Automated HTML Run Summary Emails)
- **Version Control:** GitHub Integration (`main` branch workflow)

---

## 🔄 ADF Pipeline Architecture

### 1. `pl_master` — End-to-End Orchestrator
![Master Pipeline](assets/pl_master.png)
- Executes **`pl_source_silver_main`** in parallel for both `postgres` and `adls_csv` source systems.
- Upon successful completion of both ingestion branches, triggers **`pl_silver_to_gold`** to build business-ready Gold tables.
- Concludes by invoking **`pl_send_email`** to deliver a full pipeline execution report.

---

### 2. `pl_source_silver_main` — Source-to-Silver Controller
- **Parameters:** `source_system`, `adf_run_id`
- Queries `control.table_config` via `Lookup` (`read_source_table_list`) to fetch all active tables for the specified source system.
- Iterates through each table inside a `ForEach` loop (`ingest_all_tables`), logging `In Progress` in `audit_log`, invoking `pl_source_silver_inner`, and capturing failure states on error.

---

### 3. `pl_source_silver_inner` — Dynamic Ingestion & Silver Transformation Worker
![Inner Pipeline](assets/pl_source_silver_inner.png)
- **Parameters:** `table_id`, `adf_run_id`
- **Incremental Watermarking:** Evaluates load type (`Full` vs. `Incremental`) using `If Condition` (`check load type`) and reads/updates high-watermarks in Azure SQL DB.
- **Multi-Source Routing:** Uses a `Switch` activity (`check_source_system`) to dynamically copy data from either Neon PostgreSQL or ADLS Gen2 CSV folders into the ADLS landing zone.
- **Lakehouse Execution:** Triggers reusable Databricks notebooks (`landing_to_bronze` and `bronze_to_silver`) sequentially and updates `audit_log` upon completion.

---

### 4. `pl_silver_to_gold` — Gold Layer Aggregation Orchestrator
- **Parameters:** `adf_run_id`
- Reads active Gold-layer table definitions from the metadata database and iterates through them to run the Databricks `silver_to_gold` transformation notebook while tracking run metrics in `audit_log`.

---

### 5. `pl_send_email` & Azure Logic Apps — Automated Alerting
![Email Pipeline](assets/pl_send_email.png)
![Logic App Workflow](assets/logic_app_workflow.png)
- **ADF Pipeline (`pl_send_email`):** Parameterized by `adf_run_id`, it queries `audit_log` for total failed table counts and per-table execution statuses, formats the HTML email subject, header, table payload, and footer via `Set variable` activities, and invokes the Logic App HTTP endpoint via a `Web` activity.
- **Azure Logic Apps (`caresync-logic-apps`):** Receives the HTTP POST payload from ADF (`When an HTTP request is received`), formats the run summary table (`Create HTML table` & `Compose`), and dispatches the final status report via email (`Send email (V2)`).

---

## 🗂️ Repository Structure

```text
caresync_adf_repo/
├── README.md
├── assets/                   # Architecture, ADF pipelines & Logic App screenshots
├── logic-apps/               # Exported Logic App workflow JSON (caresync-logic-apps.json)
├── pipeline/                 # ADF pipeline definitions (pl_master, pl_source_silver_main, etc.)
├── dataset/                  # Parameterized Azure SQL, PostgreSQL & ADLS datasets
├── linkedService/            # Key Vault-backed connections to SQL DB, PostgreSQL, ADLS & Databricks
└── factory/                  # Data Factory instance configuration (caresync-adf-project-2)
