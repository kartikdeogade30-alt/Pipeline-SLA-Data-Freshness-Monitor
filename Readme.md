# Pipeline SLA & Data Freshness Monitor

## Overview

The Pipeline SLA & Data Freshness Monitor is an end-to-end Databricks Data Engineering project that implements a Medallion Architecture (Bronze, Silver, Gold) pipeline with integrated monitoring capabilities.

The solution ingests order data from a Unity Catalog Volume, processes it through multiple transformation layers, evaluates pipeline health using SLA and freshness checks, generates alerts, and presents operational metrics through a Databricks Dashboard.

This project demonstrates core Data Engineering concepts including Delta Lake, Databricks Workflows, Unity Catalog, Data Quality Monitoring, and Pipeline Observability.

---

## Problem Statement

Organizations rely on data pipelines to power analytics and reporting. However, pipeline failures, delayed executions, and stale datasets can lead to inaccurate business decisions.

Common challenges include:

* Lack of visibility into pipeline health
* Missed SLA commitments
* Stale or outdated datasets
* Delayed detection of operational issues
* Limited monitoring and alerting capabilities

This project addresses these challenges by providing an automated monitoring framework for ETL pipelines running on Databricks.

---

## Solution Architecture

```text
orders.csv
      │
      ▼
Unity Catalog Volume
      │
      ▼
Bronze Layer
(raw ingestion)
      │
      ▼
Silver Layer
(cleaned & validated)
      │
      ▼
Gold Layer
(business aggregations)
      │
      ▼
Monitoring Layer
(SLA & Freshness Checks)
      │
      ▼
Alerts & Dashboard
```

---

## Tech Stack

### Platform

* Databricks Free Edition

### Data Processing

* PySpark
* Delta Lake

### Storage

* Unity Catalog Volumes
* Delta Tables

### Orchestration

* Databricks Workflows

### Visualization

* Databricks Dashboards

### Programming Language

* Python

---

## Medallion Architecture

### Bronze Layer

Purpose:

* Store raw source data exactly as received
* Maintain auditability
* Support reprocessing if needed

Table:

* `bronze_orders`

Operations:

* CSV ingestion
* Load timestamp generation

---

### Silver Layer

Purpose:

* Data cleansing
* Data quality validation
* Business rule enforcement

Table:

* `silver_orders`

Operations:

* Remove cancelled orders
* Remove duplicates
* Handle null values
* Create business classifications

---

### Gold Layer

Purpose:

* Business-ready analytics
* Dashboard consumption
* Reporting optimization

Table:

* `gold_orders`

Metrics Generated:

* Total Revenue
* Total Orders
* Average Order Value
* Revenue by Status
* Revenue by Order Category

---

## Monitoring Framework

### SLA Monitoring

The framework evaluates pipeline execution performance against predefined SLA thresholds.

Monitored Metrics:

* Expected Runtime
* Actual Runtime
* SLA Compliance Status

Possible States:

* HEALTHY
* BREACH

---

### Data Freshness Monitoring

Freshness is calculated using ingestion timestamps stored in the Bronze layer.

Monitored Metrics:

* Latest Data Arrival Time
* Current Timestamp
* Data Age (Minutes)

Possible States:

* FRESH
* STALE

---

### Alert Generation

The monitoring framework automatically generates alerts based on pipeline health.

Priority Levels:

| Priority | Description    |
| -------- | -------------- |
| P1       | Critical Issue |
| P2       | Warning        |
| P3       | Healthy        |

Generated Tables:

* `monitoring_summary`
* `alerts`

---

## Workflow Orchestration

Databricks Workflow:

```text
bronze_ingestion
        │
        ▼
silver_transformation
        │
        ▼
gold_aggregation
        │
        ▼
monitoring
```

Each stage executes sequentially and updates the downstream layer.

---

## Dashboard Features

### Business KPIs

* Total Revenue
* Total Orders

### Operational KPIs

* Healthy Pipelines
* Critical Pipelines

### Monitoring Views

* Revenue by Order Status
* Pipeline Health Summary
* Alert Summary

---

## Project Structure

```text
project/
│
├── orders.csv
│
├── 01_ingestion_bronze
├── 02_transform_silver
├── 03_aggregate_gold
├── 04_monitoring
│
├── bronze_orders
├── silver_orders
├── gold_orders
│
├── monitoring_summary
├── alerts
│
└── Orders_ETL_Workflow
```

---

## Key Learnings

* Databricks Fundamentals
* Delta Lake Architecture
* Unity Catalog
* Data Engineering Workflows
* ETL Pipeline Monitoring
* Data Freshness Validation
* SLA Management
* Dashboard Development
* Medallion Architecture Design

---

## Future Enhancements

* Real-time monitoring using Structured Streaming
* Email and Slack alert integration
* Workflow runtime tracking from Databricks system tables
* Advanced anomaly detection
* Automated remediation workflows
* Multi-pipeline monitoring support

---

## Author

Kartik Deogade

CDAC DBDA | Data Engineering & Analytics Enthusiast

Project developed as part of Databricks Data Engineering and Pipeline Monitoring learning initiative.
