# PayStream
## Payment Transaction Processing and Analytics Platform

**Project Category:** Data Engineering  
**Platform:** Databricks Free Edition  
**Architecture:** Medallion Architecture (Bronze, Silver, Gold)

---

# 1. Introduction

PayStream is an end-to-end payment transaction processing and analytics platform developed using Databricks.

The project simulates payment transaction events and processes them through a data engineering pipeline. It uses Python for payment event generation, Spark Structured Streaming for ingestion, PySpark for data transformation, and Delta Lake for storing processed datasets.

The platform follows the Medallion Architecture, separating raw data ingestion, data cleansing, and business-level analytics into three layers: Bronze, Silver, and Gold.

The final analytical datasets are used to build an interactive Databricks AI/BI dashboard.

# 2. Problem Statement

Payment systems generate transaction data containing different payment methods, transaction statuses, customer details, and transaction amounts.

Raw transaction data may contain:
- Duplicate transaction records.
- Missing customer or transaction identifiers.
- Invalid transaction amounts.
- Inconsistent payment status formats.
- Invalid or unexpected payment statuses.

These data-quality issues can affect reporting accuracy and business decisions.

A structured data engineering solution is required to ingest, validate, transform, and analyze payment transaction data.

# 3. Project Objectives

The primary objectives are:

1. Simulate payment transaction event generation.
2. Ingest JSON transaction files using Spark Structured Streaming.
3. Store raw data in the Bronze layer.
4. Clean and validate records in the Silver layer.
5. Generate analytical datasets in the Gold layer.
6. Automate pipeline execution using Databricks Workflows.
7. Build a dashboard for payment analytics.

# 4. Technology Stack

| Technology | Implementation |
|---|---|
| Python | Payment event generation |
| PySpark | Data transformation |
| Apache Spark Structured Streaming | Data ingestion |
| Delta Lake | Data storage |
| Databricks | Processing platform |
| Unity Catalog | Data governance and organization |
| Unity Catalog Volumes | JSON input files and checkpoints |
| Databricks Workflows | Pipeline orchestration |
| Databricks AI/BI | Dashboard development |

# 5. System Architecture

The project follows a Medallion Architecture.

**Processing flow:**

Python Payment Event Generator → JSON Files → Unity Catalog Volume → Spark Structured Streaming → Bronze → Silver → Gold → AI/BI Dashboard

Databricks Workflows orchestrate the Bronze, Silver, and Gold notebook tasks.

The architecture diagram is available in the repository:

`architecture/PayStream_Architecture_Diagram.png`

# 6. Data Generation and Input

A Python-based setup notebook generates simulated payment transaction events.

The initial dataset contains 100 payment records distributed across 10 JSON Lines files, with 10 records per file.

Additional test records are introduced to verify data-quality handling.

### Transaction attributes

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| customer_id | Customer identifier |
| amount | Payment amount |
| payment_method | Payment method |
| payment_status | Transaction status |
| transaction_timestamp | Transaction date and time |

### Payment methods

- UPI
- Credit Card
- Debit Card
- Net Banking
- Wallet

### Payment statuses

- SUCCESS
- FAILED
- PENDING
- CANCELLED

### Input storage

`/Volumes/paystream/default/payments_input/`

The input directory contains 10 JSON files.

# 7. Bronze Layer – Data Ingestion

The Bronze layer is responsible for ingesting raw payment transaction records.

### Implementation

- Reads JSON Lines files from a Unity Catalog Volume.
- Uses Spark Structured Streaming.
- Applies an explicitly defined schema.
- Writes ingested records into a Delta table.
- Uses checkpointing to track processed files.
- Uses the AvailableNow trigger to process available input files and then terminate.

### Bronze table

`paystream.paystream_bronze.transactions`

### Additional test records

Six additional records are introduced to test data-quality scenarios:

1. Duplicate transaction ID.
2. Null customer ID.
3. Negative transaction amount.
4. Zero transaction amount.
5. Unknown payment status.
6. Lowercase payment status.

**Purpose:** Preserve raw transaction data and provide a foundation for downstream transformations.

# 8. Silver Layer – Data Cleaning and Validation

The Silver layer transforms raw records into clean and reliable transaction data.

### Transformations performed

**1. Duplicate removal**

- Identifies duplicate transaction IDs.
- Uses a Window function and row numbering.
- Retains the earliest transaction timestamp for duplicate transaction IDs.

**2. Status standardization**

- Removes unnecessary leading and trailing spaces.
- Converts payment statuses into uppercase.
- Standardizes inconsistent values such as `success` into `SUCCESS`.

**3. Data validation**

The following rules are applied:

| Validation rule | Expected condition |
|---|---|
| Transaction ID | Must not be null or blank |
| Customer ID | Must not be null or blank |
| Amount | Must be greater than zero |
| Payment method | Must not be null |
| Transaction timestamp | Must not be null |
| Payment status | Must belong to the accepted status list |

### Silver tables

**Valid transactions**

`paystream.paystream_silver.transactions`

**Rejected transactions**

`paystream.paystream_silver.rejected_transactions`

Invalid records are separated from valid records for further inspection.

# 9. Gold Layer – Business Analytics

The Gold layer contains business-ready analytical datasets derived from the validated Silver data.

Five Delta tables are created.

### 1. Transaction Summary

Provides an overall summary of processed payment transactions.

Table:

`paystream.paystream_gold.transaction_summary`

### 2. Payment Status Analysis

Analyzes the distribution of transactions across payment statuses.

Table:

`paystream.paystream_gold.payment_status_analysis`

### 3. Payment Rates

Provides payment rate metrics based on the valid transaction dataset.

Table:

`paystream.paystream_gold.payment_rates`

### 4. Payment Method Analysis

Analyzes transaction activity across different payment methods.

Table:

`paystream.paystream_gold.payment_method_analysis`

### 5. Daily Transaction Analysis

Provides daily transaction-level analytical insights.

Table:

`paystream.paystream_gold.daily_transaction_analysis`

# 10. Workflow Orchestration

Databricks Workflows are used to automate the execution of the complete data pipeline.

### Workflow name

`PayStream_End_to_End_Pipeline`

### Workflow tasks

| Task | Notebook | Dependency |
|---|---|---|
| Bronze_Ingestion | 02_Bronze_Streaming | None |
| Silver_Transformation | 03_Silver_Transformation | Bronze |
| Gold_Analytics | 04_Gold_Analytics | Silver |

The tasks execute sequentially based on successful completion of their dependencies.

The complete workflow was executed successfully.

# 11. Payment Intelligence Dashboard

A Databricks AI/BI dashboard was developed using the five Gold analytical datasets.

### Dashboard name

`PayStream – Payment Intelligence Dashboard`

### Dashboard components

- Overall transaction summary.
- Payment status distribution.
- Payment rate metrics.
- Payment method analysis.
- Daily transaction trends.

The dashboard provides a consolidated view of payment transaction activity and supports business-level analysis.

# 12. Data Quality and Validation Results

The project uses 100 generated records and 6 additional test records.

### Final processing results

| Metric | Record Count |
|---|---:|
| Bronze records | 106 |
| Duplicate records removed | 1 |
| Silver valid records | 101 |
| Rejected records | 4 |

After removing one duplicate, 105 records remain for validation. Of these, 101 are accepted and 4 are rejected.

The lowercase payment status is standardized and accepted rather than rejected.

# 13. Project Execution Sequence

The notebooks should be explored in the following order:

1. `01_PayStream_Setup` – Generates payment transaction data and prepares the environment.
2. `02_Bronze_Streaming` – Ingests raw JSON transaction files.
3. `03_Silver_Transformation` – Cleans, deduplicates, and validates transaction records.
4. `04_Gold_Analytics` – Creates business-level analytical tables.

The Databricks Workflow orchestrates the Bronze, Silver, and Gold processing stages.

# 14. Repository Structure

```text
paystream-payment-analytics/
│
├── README.md
│
├── architecture/
│   └── PayStream_Architecture_Diagram.png
│
├── notebooks/
│   ├── 01_PayStream_Setup.py
│   ├── 02_Bronze_Streaming.py
│   ├── 03_Silver_Transformation.py
│   └── 04_Gold_Analytics.py
│
├── dashboard/
│
└── documentation/
    └── PayStream.md
```

# 15. Key Learnings

Through this project, the following data engineering concepts were implemented:

- PySpark DataFrame operations.
- Spark Structured Streaming.
- Delta Lake table creation and management.
- Medallion Architecture.
- Data cleansing and validation.
- Window functions and deduplication.
- Unity Catalog Volumes.
- Checkpointing.
- Databricks Workflows.
- Analytical data modeling.
- Databricks AI/BI dashboards.

# 16. Future Enhancements

Potential improvements include:

- Integrating a live payment event source.
- Implementing continuous streaming ingestion.
- Adding automated data-quality monitoring.
- Introducing pipeline failure alerts.
- Implementing incremental processing optimizations.
- Expanding payment analytics with additional business metrics.

# 17. Conclusion

PayStream demonstrates an end-to-end data engineering workflow using Databricks.

The project covers simulated payment event generation, structured streaming ingestion, data-quality validation, Medallion Architecture, Delta Lake storage, workflow orchestration, and business intelligence reporting.

It demonstrates practical knowledge of building and managing a structured data pipeline using modern data engineering technologies.

---

**Project Name:** PayStream  
**Project Type:** Payment Transaction Processing and Analytics Platform  
**Domain:** Data Engineering  
**Platform:** Databricks
