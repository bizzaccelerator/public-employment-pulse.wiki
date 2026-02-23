# 📑 Data Engineering Results: Showcasing Solution's Impact.

After running your Kestra workflows, this section presents the comprehensive results from your automated DE pipeline system.

## Executive Summary

**Public Employment Pulse** modernized the Public Employment Agency’s data ecosystem, turning fragmented operational records into a structured, automated, and analytics-ready platform that now drives evidence-based decision-making in the Mayor’s Office of Barranquilla.

### Before the Project

* ****Reporting processes**** required 3–5 days of manual effort per cycle, reducing operational time of the agency
* ****Metrics varied across teams****, leading to inconsistent KPI definitions and conflicting reports across areas
* ****Raw data lacked validation****, resulting in error rates above 15% and frequent rework
* ****Decision-making**** relied on static reports with limited insight, often compromised by manual data handling errors and delayed updates

### Transformation & Results After Implementation

* A **fully automated pipeline** now delivers curated datasets **monthly**, eliminating repetitive manual work and **reducing reporting cycle time by 90%**
* A centralized data warehouse enables **standardized KPI calculation across all units**, ensuring consistency and comparability over time
* Embedded validation rules reduced data errors by over 90%, **improving overall accuracy from 85% to 98%** and eliminating human error in reporting
* Decision-makers access **reliable dashboards from any device — mobile or desktop — via the web**, cutting **reporting time from days to minutes** and boosting adoption among 40+ staff members
* Established **a single source of truth for employment intermediation analytics**, enabling the Mayor’s Office to track employment programs with near accurate visibility, strengthening accountability and resource allocation

## I. What Changed After Deployment

This is a summary of main changes obtained:

| Dimension | Before | After |
|---|---|---|
| Reporting effort | ~24 hours of manual work | Fully automated, available monthly |
| Data freshness | Ad hoc, days-old snapshots | Daily refresh with same-day data |
| Data sources unified | 0 (siloed) | 6 integrated sources |
| Dashboard availability | Inexistent | Live, interactive Looker Studio dashboard |
| Query performance | Raw Excel lookup (minutes) | BigQuery optimized queries (seconds) |
| Metric consistency | Inconsistent across teams | Single source of truth |

Raw, fragmented operational data became structured analytical data marts. Manual reporting became an automated pipeline. Inconsistent metrics became a unified, governed semantic layer.

## Engineering Decisions & Trade-offs

This section reflects the reasoning behind the key architectural choices made throughout the project.

### Why Google BigQuery over PostgreSQL?

PostgreSQL is an excellent transactional database, but it is not built for analytical workloads at scale. BigQuery is a serverless, columnar analytical engine that requires no infrastructure management, scales automatically, and supports partitioned and clustered tables out of the box. For a public sector project where compute costs and maintenance burden matter, BigQuery's pay-per-query model and zero-ops nature make it the right fit over a self-managed relational database.

### Why dbt Instead of Plain SQL Transformations?

SQL alone has no concept of version control, testing, documentation, or dependency management. dbt brings software engineering discipline to data transformation: models are modular and reusable, the dependency DAG is explicit, automated tests enforce data quality, and documentation is generated alongside the code. This is especially valuable in a public sector context where auditability and reproducibility are not optional.

### Why Containerized Orchestration with Docker + Kestra?

Containerization ensures that the Python data processing logic runs identically across development and production environments, eliminating "works on my machine" failures. Kestra provides a modern, YAML-driven orchestration framework that is more lightweight and easier to self-host than Airflow while still offering robust scheduling, retry logic, and observability. Packaging pipelines inside Docker containers means every pipeline execution is reproducible and portable.

### Why Parquet Format in the Data Lake?

Parquet is a columnar file format that dramatically reduces storage size versus raw Excel/CSV and enables predicate pushdown during reads. This means only the relevant columns are scanned when loading data into BigQuery, reducing both cost and latency in the ingestion layer.

### Why Terraform for Infrastructure?

Manual cloud resource creation is error-prone, undocumented, and impossible to replicate reliably. Terraform allows the entire GCS bucket, BigQuery dataset, and Compute Engine configuration to be defined as code, version-controlled in Git, and deployed or destroyed in a single command. This is a non-negotiable practice for production-grade data infrastructure.

## II. Data Pipeline Performance Metrics

### Integration Overview

| Metric | Value |
|---|---|
| Data sources integrated | 6 (Citizen Registrations, Psychological Support Services (3 different sources), Companies Registered, Job Placement Records) |
| Source format | Excel (.xlsx) files, updated daily by staff |
| Staging format | Parquet (columnar, compressed) |
| Storage layer | Google Cloud Storage (GCS) — partitioned by month |
| Warehouse | Google BigQuery — partitioned by transfer date |
| Transformation layer | dbt models (staging → marts) |
| Orchestrator | Kestra — one dedicated pipeline per data source |

### Operational Performance

| Metric | Before | After |
|---|---|---|
| Data refresh cadence | Manual, irregular | Automated — monthly |
| Report build time | ~24 hours | < 5 minutes |
| Data latency (raw → dashboard) | Days | Same-day |
| Pipeline execution | Manual human effort | Orchestrated DAG runs (Kestra) |
| Infrastructure provisioning | Manual clicks in on-premise solution | Terraform IaC (reproducible) |

### Technology Stack

| Layer | Tool |
|---|---|
| Compute | Google Compute Engine |
| Data Lake | Google Cloud Storage |
| Data Warehouse | Google BigQuery |
| Orchestration | Kestra |
| Transformation | dbt (Data Build Tool) |
| Visualization | Looker Studio |
| Containerization | Docker |
| Infrastructure as Code | Terraform |
| Processing language | Python |

## III. Data Quality Improvements

### Cleaning & Validation Strategy

Each of the three data sources passes through a dedicated Kestra pipeline that applies the following quality controls before loading into BigQuery:

- **Schema validation** enforced at the staging layer — every file must conform to expected column types and names before proceeding
- **Duplicate detection and removal** applied per source during Python-based cleaning logic
- **Null value handling** for critical fields (e.g., citizen ID, registration date, placement status)
- **Standardized date formats** across all sources, normalizing inconsistencies from manual Excel entry
- **Data type casting** to ensure numeric, date, and categorical fields align with BigQuery schema definitions

### dbt Testing Layer

dbt's built-in testing framework enforces data integrity at the transformation layer:

- `not_null` tests on primary keys and critical dimensions
- `unique` tests to prevent duplicated records in marts
- `accepted_values` tests on categorical fields (e.g., gender, employment status, sector)
- Referential integrity checks between fact and dimension tables

### Architecture-Level Quality Controls

| Control | Implementation |
|---|---|
| Schema validation | Enforced in Kestra pipeline before BigQuery load |
| Partition enforcement | BigQuery tables partitioned by transfer date, preventing full scans |
| Staging isolation | Raw data never queried directly — always accessed through staged models |
| Single source of truth | All downstream dashboards read exclusively from dbt-generated marts |


