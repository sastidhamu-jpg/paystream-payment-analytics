# PayStream – Payment Transaction Processing and Analytics Platform

A Databricks-based payment transaction processing and analytics platform built using PySpark, Spark Structured Streaming, Delta Lake, and Medallion Architecture.

## Project Overview

PayStream is a data engineering project designed to simulate payment transaction ingestion, data cleansing, validation, transformation, and analytics.

The platform processes simulated payment events through a structured Bronze, Silver, and Gold architecture. It transforms raw transaction data into reliable analytical datasets and presents key payment insights through a Databricks AI/BI dashboard.

## Problem Statement

Payment platforms generate large volumes of transaction data with different payment methods, transaction statuses, and data-quality issues.

Raw transaction data may contain duplicate records, missing values, invalid amounts, and inconsistent status formats. Without proper data processing, these issues can affect reporting accuracy and business decisions.

## Proposed Solution

PayStream implements an end-to-end data pipeline on Databricks to:

- Ingest simulated payment events using Spark Structured Streaming.
- Store raw transaction records in the Bronze layer.
- Clean, standardize, deduplicate, and validate records in the Silver layer.
- Generate business-level analytical datasets in the Gold layer.
- Automate pipeline execution using Databricks Workflows.
- Visualize payment insights using Databricks AI/BI Dashboards.

## Architecture

![PayStream Architecture](architecture/PayStream_Architecture_Diagram.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Payment event generation |
| PySpark | Data processing and transformation |
| Apache Spark Structured Streaming | Payment event ingestion |
| Delta Lake | Reliable data storage |
| Databricks | Data engineering platform |
| Unity Catalog Volumes | Input file and checkpoint storage |
| Databricks Workflows | Pipeline orchestration |
| Databricks AI/BI Dashboards | Data visualization |

## Medallion Architecture

### 1. Bronze Layer – Raw Data Ingestion

- Ingests payment events from JSON files.
- Uses Spark Structured Streaming with the AvailableNow trigger.
- Stores raw records in a Delta table.
- Uses checkpointing to track processed input files.

**Table:** `paystream.paystream_bronze.transactions`

### 2. Silver Layer – Data Cleaning and Validation

- Removes duplicate transaction IDs.
- Standardizes payment status values.
- Validates required fields.
- Rejects null or blank identifiers.
- Rejects zero and negative transaction amounts.
- Validates payment statuses against accepted values.

**Tables:**
- `paystream.paystream_silver.transactions`
- `paystream.paystream_silver.rejected_transactions`

### 3. Gold Layer – Business Analytics

Creates analytical datasets for payment reporting and business insights.

**Gold tables:**

1. `transaction_summary`
2. `payment_status_analysis`
3. `payment_rates`
4. `payment_method_analysis`
5. `daily_transaction_analysis`

All tables are stored under `paystream.paystream_gold`.

## Workflow Orchestration

The end-to-end pipeline is orchestrated using Databricks Workflows with three dependent notebook tasks:

1. Bronze Ingestion
2. Silver Transformation
3. Gold Analytics

Each task runs after its upstream dependency completes successfully.

## Dashboard – Payment Intelligence

The Databricks AI/BI dashboard provides insights into:

- Overall transaction summary
- Payment status distribution
- Payment success and other payment rates
- Payment method analysis
- Daily transaction trends

## Data Quality Results

The project uses 100 generated payment events and 6 additional test records to validate data-quality handling.

| Metric | Result |
|---|---:|
| Total Bronze records | 106 |
| Valid Silver records | 101 |
| Rejected records | 4 |
| Duplicate records removed | 1 |

The Silver layer retains 101 valid records and separates 4 rejected records. One duplicate is removed during deduplication.

## Repository Structure

```text
paystream-payment-analytics/
│
├── README.md
├── architecture/
│   └── PayStream_Architecture_Diagram.png
├── notebooks/
│   ├── 01_PayStream_Setup.py
│   ├── 02_Bronze_Streaming.py
│   ├── 03_Silver_Transformation.py
│   └── 04_Gold_Analytics.py
├── dashboard/
└── documentation/
    └── PROJECT_DOCUMENTATION.md
```

## How to Explore the Project

1. Review the architecture diagram.
2. Explore the notebooks in execution order.
3. Review the Bronze, Silver, and Gold Delta tables in Databricks.
4. Explore the Databricks Workflow configuration.
5. Review the AI/BI dashboard.

## Future Enhancements

- Integrate a live payment event source.
- Implement continuous streaming ingestion.
- Add advanced data-quality monitoring.
- Introduce automated pipeline failure alerts.
- Add incremental processing and performance optimization.

## Project Highlights

- End-to-end data engineering pipeline.
- Medallion Architecture implementation.
- Spark Structured Streaming and Delta Lake.
- Data cleansing and validation.
- Workflow orchestration.
- Business intelligence dashboard.

---

**Project:** PayStream – Payment Transaction Processing and Analytics Platform  
**Category:** Data Engineering  
**Platform:** Databricks
