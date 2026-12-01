# Manufacturing Production & Quality Analytics

**Building a scalable, automated manufacturing analytics pipeline using the Medallion Architecture.**

## 📌 Project Overview

This project implements an end-to-end data engineering solution for a manufacturing organization operating across multiple factories and production lines.

The organization generates operational data related to machines, production activities, quality inspections, and machine downtime. These datasets are maintained separately, making it difficult to obtain reliable insights into production efficiency, machine performance, product quality, and operational losses.

To address this challenge, this project builds an automated data pipeline using **Databricks, PySpark, Delta Lake, and Lakeflow Spark Declarative Pipelines**.

The solution ingests raw CSV files, applies data cleansing and validation, separates valid and rejected records, generates business-ready analytical tables, and delivers insights through a Databricks AI/BI Dashboard.

## 🎯 Business Objectives

- Automate ingestion of manufacturing operational data.
- Implement the Medallion Architecture (Bronze, Silver, Gold).
- Preserve original source data for traceability.
- Perform data cleansing, standardization, and validation.
- Identify duplicate, missing, and invalid records.
- Separate valid and rejected records.
- Develop analytical datasets for production, quality, and downtime.
- Orchestrate pipeline execution using Databricks Workflows.
- Deliver actionable business insights through an AI/BI Dashboard.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Unified data engineering platform |
| PySpark | Distributed data processing |
| Python | Pipeline development |
| Delta Lake | Reliable data storage |
| Auto Loader | Incremental file ingestion |
| Lakeflow Spark Declarative Pipelines | Data pipeline development |
| Medallion Architecture | Layered data processing |
| Databricks Workflows | Pipeline orchestration |
| Databricks AI/BI Dashboard | Business reporting |
| SQL | Data validation and analytics |

## 🏗️ Solution Architecture

The project follows the Medallion Architecture, organizing data into three processing layers.

```text
                 SOURCE DATA
                       |
          +------------+------------+
          |            |            |
       Machines     Production    Quality
        CSV           CSV       Inspections
                                  CSV
                       |
                Machine Downtime
                       CSV
                       |
                       ▼
              BRONZE LAYER
             Raw Data Ingestion
                       |
              Databricks Auto Loader
                       |
              Delta Streaming Tables
                       |
                       ▼
               SILVER LAYER
           Data Cleansing & Validation
                       |
             Standardization
             Data Type Conversion
             Duplicate Detection
             Business Rule Validation
                       |
                +------+------+
                |             |
                ▼             ▼
             VALID         REJECTED
             RECORDS       RECORDS
                |
                ▼
                GOLD LAYER
            Business Analytics
                |
       +--------+---------+---------+
       |        |         |         |
     Daily   Machine   Quality   Downtime
   Production Performance Analysis Analysis
       |        |         |         |
       +--------+---------+---------+
                       |
                       ▼
             DATABRICKS WORKFLOWS
                Orchestration
                       |
                       ▼
              AI/BI DASHBOARD
              Business Insights
```

### 1. Bronze Layer – Raw Data Ingestion

The Bronze layer stores the original source records without applying business transformations.

**Implementation:**
- Ingest four CSV files using Databricks Auto Loader.
- Use `cloudFiles` for file ingestion.
- Preserve source columns as strings.
- Add `ingestion_timestamp`.
- Capture `source_file_name`.
- Store the ingested data as Delta streaming tables.

**Bronze Tables:**

| Source File | Target Table |
|---|---|
| machines.csv | bronze_machines |
| production.csv | bronze_production |
| quality_inspections.csv | bronze_quality_inspections |
| machine_downtime.csv | bronze_machine_downtime |

### 2. Silver Layer – Data Cleansing & Validation

The Silver layer transforms raw records into standardized and validated datasets.

**Data Quality Implementation:**
- Trim leading and trailing spaces.
- Standardize text values and naming conventions.
- Convert dates, timestamps, numeric values, and Boolean fields.
- Detect duplicate business keys.
- Validate mandatory identifiers.
- Validate production quantities and timestamps.
- Validate inspection quantities and defect counts.
- Validate machine downtime records.
- Capture validation reasons for rejected records.

Each source dataset produces:
1. A validated staging table.
2. A valid records table.
3. A rejected records table.

**Silver Tables:**

| Dataset | Valid Table | Rejected Table |
|---|---|---|
| Machines | silver_machines | silver_machines_rejected |
| Production | silver_production | silver_production_rejected |
| Quality | silver_quality_inspections | silver_quality_inspections_rejected |
| Downtime | silver_machine_downtime | silver_machine_downtime_rejected |

Rejected records retain validation reasons and rejection metadata to support data quality investigation.

### 3. Gold Layer – Manufacturing Analytics

The Gold layer transforms validated Silver datasets into business-ready analytical tables.

| Gold Table | Business Purpose |
|---|---|
| gold_daily_production | Daily production analysis |
| gold_machine_performance | Machine-level performance analysis |
| gold_quality_analysis | Product quality and defect analysis |
| gold_downtime_analysis | Machine downtime analysis |

These datasets support reporting across factories, production lines, products, machines, and inspection activities.

## 📊 Dashboard & Business Intelligence

The project uses Databricks AI/BI Dashboard as its primary reporting solution.

The dashboard is organized into three analytical pages.

### Page 1 – Production Overview

**Key Performance Indicators:**
- Total Units Produced
- Total Ideal Units
- Output vs Ideal %
- Total Production Runs

**Visualizations:**
- Daily production trends
- Factory-wise production
- Product-wise production
- Product category production

### Page 2 – Machine Performance

**Key Performance Indicators:**
- Total Machines
- Total Units Produced
- Total Run Minutes
- Total Downtime Minutes

**Visualizations:**
- Machine-wise production
- Machine performance percentage
- Production line performance
- Machine-wise downtime

### Page 3 – Quality & Downtime

**Key Performance Indicators:**
- Total Inspected Units
- Total Defective Units
- Total Good Units
- Defect Rate %

**Visualizations:**
- Defects by product
- Defect type distribution
- Downtime by reason
- Machine-wise downtime

**Dashboard Filters:**
- Production Date
- Factory
- Product Category
- Machine
- Production Line
- Defect Type
- Downtime Reason

## 🔄 Pipeline Orchestration

Databricks Workflows manages pipeline execution and post-processing validation.

**Workflow Tasks:**

| Task | Responsibility |
|---|---|
| Task 1 | Execute the Lakeflow SDP pipeline |
| Task 2 | Run data validation checks |
| Task 3 | Confirm successful execution |

The validation task is configured to execute after successful pipeline completion.

## 📂 Source Datasets

The project uses four CSV source files.

| File | Description |
|---|---|
| machines.csv | Machine master information |
| production.csv | Production activity and output |
| quality_inspections.csv | Product inspection and defect information |
| machine_downtime.csv | Machine downtime and maintenance information |

**Dataset Relationships:**

- `machines.machine_id` → `production.machine_id`
- `production.production_id` → `quality_inspections.production_id`
- `production.production_id` → `machine_downtime.production_id`
- `machines.machine_id` → `machine_downtime.machine_id`

## 📈 Business Questions Answered

The analytical datasets are designed to answer the following business questions:

1. How many units were produced?
2. What is the actual output compared with ideal production?
3. Which factory produced the highest output?
4. Which product category contributes the most production?
5. Which machine produced the highest output?
6. Which machines have the highest downtime?
7. What is the overall defect rate?
8. Which defect type occurs most frequently?
9. Which products have the highest defective units?
10. What are the major reasons for downtime?
11. How many records were rejected during data validation?
12. How much source data was successfully processed?

## 🗄️ Databricks Environment Configuration

| Configuration | Value |
|---|---|
| Catalog | manufacturing |
| Target Schema | default |
| Source Volume Schema | manufacturing_schema |
| Volume | landing |
| Landing Path | `/Volumes/manufacturing/manufacturing_schema/landing/` |

Upload the four CSV files into the configured Databricks Volume before executing the pipeline.

## ⚙️ Implementation & Execution

### Prerequisites

- Access to a Databricks workspace.
- Unity Catalog-enabled environment with the required permissions.
- Python and PySpark support.
- Lakeflow Spark Declarative Pipelines support.
- Databricks Workflows access.
- Four source CSV files.

### Step 1 – Configure the Databricks Environment

Create the required catalog, schemas, and landing volume.

```sql
CREATE CATALOG IF NOT EXISTS manufacturing;

CREATE SCHEMA IF NOT EXISTS manufacturing.default;

CREATE SCHEMA IF NOT EXISTS manufacturing.manufacturing_schema;

CREATE VOLUME IF NOT EXISTS
manufacturing.manufacturing_schema.landing;
```

### Step 2 – Upload Source Files

Upload the following files into the landing volume:

```text
machines.csv
production.csv
quality_inspections.csv
machine_downtime.csv
```

### Step 3 – Profile the Source Data

Inspect the source datasets for:
- Total records and columns.
- Column data types.
- Missing values.
- Initial data quality issues.

### Step 4 – Develop the Lakeflow SDP Pipeline

Implement the Bronze, Silver, and Gold transformations in the pipeline Python source file.

### Step 5 – Configure Pipeline Execution

Create a Lakeflow Spark Declarative Pipeline with:

- Pipeline name: Manufacturing Production & Quality Analytics
- Language: Python
- Catalog: manufacturing
- Target Schema: default

Use triggered execution for the initial run.

### Step 6 – Configure Databricks Workflows

Create a workflow named:

`manufacturing_analytics_workflow`

Configure the pipeline task and optional validation notebook task.

### Step 7 – Build the AI/BI Dashboard

Connect the four Gold analytical tables to the dashboard and configure the three reporting pages.

## ✅ Data Quality & Validation

The project incorporates practical data quality checks to improve reporting reliability.

| Validation Area | Checks |
|---|---|
| Completeness | Mandatory identifiers must not be empty |
| Uniqueness | Business keys must be unique |
| Data Types | Correct date, timestamp, numeric, and Boolean types |
| Production | Non-negative production quantities and valid timestamps |
| Quality | Inspected units must equal defective units plus good units |
| Downtime | Valid timestamps and non-negative downtime duration |
| Reconciliation | Bronze, Silver, and Gold record and metric reconciliation |

The pipeline also maintains rejected records for further investigation.

## 📦 Project Deliverables

- Four Bronze Delta tables.
- Four Silver validated staging datasets.
- Four Silver valid datasets.
- Four Silver rejected datasets.
- Four Gold analytical tables.
- One Lakeflow Spark Declarative Pipeline.
- One Databricks Workflow.
- One optional validation notebook.
- One three-page Databricks AI/BI Dashboard.

If source formats or loading patterns differ, the corresponding parsing and ingestion strategies must be adjusted.

## 🚀 Project Outcomes

This project demonstrates an intermediate-level, end-to-end manufacturing data engineering solution using the Databricks ecosystem.

It brings together:

- Automated file ingestion.
- Distributed data processing with PySpark.
- Delta Lake storage.
- Medallion Architecture implementation.
- Data quality and validation.
- Valid and rejected record management.
- Business-oriented data modeling.
- Pipeline orchestration.
- Manufacturing analytics and dashboard reporting.

The resulting architecture provides a structured foundation for reliable manufacturing reporting and operational decision-making.


**Note:** This README describes the project scope and implementation documented in the accompanying project specification. Update the author details, repository structure, and dashboard screenshots when publishing the completed implementation.
