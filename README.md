# CareSync Health Network — Metadata-Driven Azure Data Factory Platform

> **End-to-End Healthcare Data Engineering Project | Ingestion, Orchestration, Transformation & Alerting**
>
> **Companion Repository:** `caresync-adb-repo` — Databricks Medallion Lakehouse implementation.

---

## 📌 Overview

CareSync Health Network is an end-to-end, metadata-driven healthcare data engineering platform designed to integrate clinical records from multiple data sources, automate data ingestion, orchestrate lakehouse transformations, and provide execution monitoring through automated email notifications.

This repository (`caresync_adf_repo`) contains the **Azure Data Factory implementation** responsible for data ingestion, pipeline orchestration, metadata-driven execution, audit logging, and automated alerting.

The platform dynamically ingests internal healthcare records from **Neon PostgreSQL** and external partner CSV files from **Azure Data Lake Storage Gen2 (ADLS Gen2)**. Azure Data Factory coordinates the ingestion workflows and invokes Azure Databricks notebooks to process data through the Medallion architecture (Bronze → Silver → Gold).

Execution metadata, table configurations, incremental watermarks, and pipeline audit information are maintained in **Azure SQL Database**. Upon completion of the orchestration workflow, **Azure Logic Apps** generates and distributes formatted HTML execution summaries through email.

The overall implementation is divided into two repositories:

- **ADF Repository:** Source ingestion, pipeline orchestration, metadata management, auditing, and notification workflows.
- **Databricks Repository:** PySpark transformations, Delta Lake processing, and Bronze, Silver, and Gold layer implementations.

---

## 🏗️ End-to-End Architecture

![CareSync End-to-End Architecture]

The architecture is organised into five major layers:

1. **Data Sources:** Internal healthcare records from Neon PostgreSQL and external partner CSV files stored in ADLS Gen2.
2. **Ingestion & Orchestration:** Azure Data Factory manages metadata-driven ingestion, source routing, pipeline execution, and downstream dependencies.
3. **Data Transformation:** Azure Databricks processes ingested data through the Bronze, Silver, and Gold layers using PySpark and Delta Lake.
4. **Metadata, Auditing & Governance:** Azure SQL Database maintains configuration, watermark, and audit information. Azure Key Vault manages secret references, while Unity Catalog supports data governance.
5. **Monitoring & Consumption:** Azure Logic Apps distributes pipeline execution summaries, while curated Gold-layer data supports downstream analytics and reporting.

**Project focus:** This repository specifically implements the Azure Data Factory ingestion and orchestration layer, highlighted in the architecture diagram.

---

## 🛠️ Core Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Relational Data Source | Neon PostgreSQL | Internal healthcare records |
| File-Based Data Source | Azure Data Lake Storage Gen2 | External partner CSV files |
| Data Ingestion | Azure Data Factory | Dynamic source ingestion and pipeline execution |
| Pipeline Orchestration | Azure Data Factory | Lookup, ForEach, Switch, If Condition, Execute Pipeline and Web activities |
| Metadata Management | Azure SQL Database | Table configuration and execution metadata |
| Incremental Processing | Watermark Mechanism | Tracks previously processed data boundaries |
| Data Transformation | Azure Databricks | Distributed data processing |
| Processing Framework | PySpark | Data transformation and processing |
| Storage Format | Delta Lake | Reliable lakehouse storage |
| Data Architecture | Medallion Architecture | Bronze, Silver and Gold processing layers |
| Security | Azure Key Vault | Secure storage and retrieval of credentials |
| Governance | Unity Catalog | Databricks data governance |
| Monitoring & Alerting | Azure Logic Apps | Automated HTML email notifications |
| Version Control | GitHub | Source code and pipeline version management |

---

## 🔄 ADF Pipeline Architecture

The Azure Data Factory implementation consists of five interconnected pipelines.

### 1. `pl_master` — End-to-End Orchestrator

![Master Pipeline](assets/screenshots/pipelines/pl_master.webp)

The master pipeline coordinates the complete ingestion and transformation workflow.

**Responsibilities:**

- Executes `pl_source_silver_main` twice, using separate source-system parameters for `neon_postgres` and `adls_csv`.
- Passes the ADF execution Run ID (`@pipeline().RunId`) to downstream pipelines for end-to-end execution tracking.
- Executes both source ingestion branches independently, allowing them to run concurrently.
- Invokes `pl_silver_to_gold` after both source branches reach their configured `Completed` dependency condition.
- Invokes `pl_send_email` after the Gold pipeline reaches its configured `Completed` dependency condition.

**Key concept:** A single master pipeline coordinates multiple source systems and downstream processing workflows without requiring separate hardcoded orchestration pipelines for each source.

### 2. `pl_source_silver_main` — Source-to-Silver Controller

![Source Silver Main Pipeline](assets/screenshots/pipelines/pl_source_silver_main.webp)

This pipeline acts as the controller for metadata-driven ingestion.

**Parameters:**
- `source_system`
- `adf_run_id`

**Responsibilities:**

- Queries `ctrl.table_config` using a Lookup activity to retrieve active tables belonging to the specified source system.
- Uses a `ForEach` activity (`ingest_all_tables`) to iterate through the returned table configurations.
- Executes table ingestion activities in parallel using the configured non-sequential iteration mode.
- Inserts an `IN_PROGRESS` record into `ctrl.audit_log` before starting individual table processing.
- Invokes `pl_source_silver_inner` for each table, passing its `table_id` and the parent execution Run ID.
- Captures failed child-pipeline executions and updates the corresponding audit records.

**Key concept:** New tables can be introduced through metadata configuration rather than requiring a separate ingestion pipeline for every table.

### 3. `pl_source_silver_inner` — Dynamic Ingestion & Silver Transformation Worker

![Source Silver Inner Pipeline](assets/screenshots/pipelines/pl_source_silver_inner.webp)

This pipeline performs the actual per-table ingestion and coordinates the initial lakehouse transformation stages.

**Parameters:**
- `table_id`
- `adf_run_id`

**Responsibilities:**

- Retrieves table-specific configuration from `ctrl.table_config`.
- Evaluates the configured load type using an `If Condition` activity to distinguish between Full and Incremental loading.
- Reads the previously stored watermark from `ctrl.watermark` for non-full loads.
- Uses a `Switch` activity (`check_source_system`) to route ingestion according to the configured source system.
- Copies data from Neon PostgreSQL or ADLS Gen2 CSV sources into the ADLS Gen2 landing area.
- Invokes the Databricks `landing_to_bronze` notebook to load data into the Bronze layer.
- Invokes the `bronze_to_silver` notebook to perform subsequent Silver-layer processing.
- Updates `ctrl.audit_log` with execution status and processing metrics returned by the Databricks notebook.
- Updates the watermark after successful Silver processing for non-full loads.

**Key concept:** A reusable ingestion worker handles different source systems and table configurations through parameterisation and metadata-driven execution.

### 4. `pl_silver_to_gold` — Gold Layer Aggregation Orchestrator

![Silver to Gold Pipeline](assets/screenshots/pipelines/pl_silver_to_gold.webp)

This pipeline coordinates the final transformation stage of the Medallion architecture.

**Parameters:**
- `adf_run_id`

**Responsibilities:**

- Retrieves active Gold-layer table definitions from `ctrl.table_config`.
- Iterates through the configured Gold tables using a `ForEach` activity.
- Dynamically invokes the corresponding Databricks Gold transformation notebook.
- Records `IN_PROGRESS`, `SUCCESS`, and `FAILED` execution states in `ctrl.audit_log`.
- Captures processing information returned by the Databricks notebooks.

**Key concept:** Gold-layer processing is metadata-driven, allowing multiple analytical tables to be orchestrated through a reusable pipeline.

### 5. `pl_send_email` — Pipeline Execution Summary & Alerting

![Email Pipeline](assets/screenshots/pipelines/pl_send_email.webp)

This pipeline prepares an execution summary and sends the results to Azure Logic Apps.

**Parameters:**
- `adf_run_id`

**Responsibilities:**

- Queries `ctrl.audit_log` to retrieve execution statuses for the current ADF Run ID.
- Calculates the overall failed execution count.
- Dynamically prepares the email subject based on the environment and execution status.
- Builds the email header, footer, and table-level execution details using `Set Variable` activities.
- Constructs a structured JSON payload containing the execution summary.
- Invokes the Azure Logic App HTTP endpoint using an ADF Web activity.

**Key concept:** Pipeline execution information is consolidated into a structured notification payload rather than requiring manual monitoring of individual pipeline runs.

---

## 📧 Azure Logic Apps — Automated Email Notification

![Logic App Workflow](assets/screenshots/logic-apps/logic_app_email_workflow.webp)

Azure Logic Apps handles the final email delivery process.

The workflow consists of the following activities:

1. **When an HTTP request is received:** Accepts the execution summary payload sent by Azure Data Factory.
2. **Create HTML table:** Converts the table-level execution information into an HTML table.
3. **Compose:** Assembles the final email content using the supplied subject, header, footer, and execution details.
4. **Send email (V2):** Delivers the formatted pipeline execution summary through email.

The notification includes the execution status of individual tables and the overall pipeline outcome.

**Integration flow:**

`Azure Data Factory → HTTP POST → Azure Logic Apps → HTML Formatting → Email Notification`

---

## 🗄️ Metadata Management & Auditing

Azure SQL Database acts as the central metadata and execution-tracking repository for the ADF implementation.

The pipeline workflows use three important metadata structures:

| Metadata object | Responsibility |
|---|---|
| `ctrl.table_config` | Stores source-specific table configurations, load types, table mappings, and processing metadata |
| `ctrl.watermark` | Stores the last recorded watermark value for incremental processing |
| `ctrl.audit_log` | Maintains table-level execution status, processing timestamps, and execution metrics |

### Metadata-Driven Execution

Instead of maintaining separate hardcoded pipelines for individual tables, the framework uses configuration records to determine:

- Which tables should be processed.
- Which source system should be used.
- Whether the table requires Full or Incremental loading.
- Which source and target table mappings should be applied.
- Which Bronze, Silver, and Gold table configurations should be used.

This approach makes the ingestion framework reusable and easier to extend when additional tables are introduced.

---



## 🚀 Key Engineering Concepts Demonstrated

- Metadata-driven data ingestion and orchestration.
- Parameterised and reusable Azure Data Factory pipelines.
- Multi-source data integration using PostgreSQL and ADLS Gen2.
- Parallel processing using `ForEach` activities.
- Dynamic source routing using `Switch` activities.
- Full and Incremental data loading strategies.
- Watermark-based incremental processing.
- Medallion architecture implementation using Azure Databricks.
- Pipeline execution auditing and failure tracking.
- Parent-child pipeline orchestration.
- Azure Data Factory and Azure Logic Apps integration.
- Automated HTML email reporting.
- GitHub-based source control for Azure Data Factory artefacts.

---

## 📌 Project Scope

This repository focuses on the **Azure Data Factory ingestion, orchestration, metadata management, auditing, and notification layer**.

The Databricks implementation is maintained separately in the companion repository `caresync-adb-repo`.

Together, both repositories represent the end-to-end CareSync healthcare data engineering platform.

---

*CareSync Health Network is a portfolio data engineering project. The architecture and workflows are designed for demonstrating cloud data engineering concepts using illustrative healthcare data.*
