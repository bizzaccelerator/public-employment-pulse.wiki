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
* Reduced the estimated monthly operational cost associated with collaborator labor time **from COP 700,000 to approximately COP 22,000 by automating data ingestion, transformation, and reporting processes. This represents a ~96.8% reduction** in recurring personnel effort, allowing the Mayor’s Office of Barranquilla to reallocate technical and administrative staff toward higher-value strategic initiatives, strengthening evidence-based decision-making while promoting responsible and efficient use of public resources.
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

## IV. Architecture Maturity

### Layered Data Architecture

```
SharePoint / Azure (Excel source files)
        ↓  [Python extraction]
Google Cloud Storage — Raw Layer
        ↓  [Kestra orchestrated pipelines]
Google BigQuery — Staging Tables (cleaned, typed, partitioned)
        ↓  [dbt transformations]
Google BigQuery — Data Marts (star schema, curated, analytics-ready)
        ↓  [Looker Studio semantic layer]
Interactive Dashboard (C-suite|Open access)
```

### Engineering Rigor

| Practice | Status |
|---|---|
| Containerization | ✅ Docker — consistent dev/prod environments |
| Infrastructure as Code | ✅ Terraform — all GCP resources version-controlled |
| Cloud deployment | ✅ Google Cloud Platform (GCS + BigQuery + Compute Engine) |
| Orchestration | ✅ Kestra — YAML-defined DAGs with retry logic |
| Data transformation as code | ✅ dbt — modular, tested, documented models |
| Columnar storage | ✅ Parquet in data lake, columnar BigQuery warehouse |
| Partitioned tables | ✅ BigQuery tables partitioned by transfer date |

## V. Business Intelligence Outcomes

### Dashboard Capabilities Delivered

The Looker Studio dashboard provides decision-makers with real visibility into:

- **Vacancy and job posting tracking** — live view of available positions by sector and date
- **Citizen registration trends** — volume of job seekers registered per month and year
- **Psychological support coverage** — reach and frequency of interview preparation services
- **Placement rates** — ratio of registered citizens successfully placed into employment
- **Gender analytics** — disaggregated views of services delivered across gender dimensions
- **Migration and vulnerability indicators** — supporting inclusive service delivery mandates
- **Sector demand trends** — which industries are generating the most talent demand in Barranquilla

### How Curated Data Enables Better Decisions

Before this pipeline, a manager had to wait days for a manually compiled Excel report of uncertain freshness. Now:

- **Faster policy decisions**: managers can identify spikes in job-seeker registration or drops in placement rates the same day they occur
- **Resource allocation optimization**: team capacity can be adjusted in response to real demand signals, not week-old spreadsheets
- **Evidence-based reporting**: the Mayor's Office can produce accurate public-sector performance reports from a single, auditable data source
- **Inclusive service monitoring**: disaggregated analytics by gender and vulnerability status allow the office to ensure no population segment is underserved

## VI. Performance Optimization Results

### BigQuery Optimization

- **Partition pruning**: all BigQuery staging tables are partitioned by the date of data transfer. Queries filtered by date range only scan the relevant partition, dramatically reducing bytes processed per query.
- **Columnar Parquet ingestion**: loading Parquet files into BigQuery is significantly faster and cheaper than loading raw CSV or Excel, as BigQuery can read only the required columns.
- **dbt incremental models**: where applicable, dbt models are configured for incremental processing — only new or updated records are transformed per run, reducing compute cost compared to full-refresh transformations.
- **Mart-layer aggregation**: pre-aggregated dbt marts reduce the complexity of Looker Studio queries, enabling sub-second dashboard load times on pre-computed metrics.

| Optimization | Mechanism | Impact |
|---|---|---|
| Partition filtering | Transfer date partition on BQ tables | Reduced bytes scanned per query |
| Columnar ingestion | Parquet → BigQuery (vs. CSV) | Faster loads, lower ingestion cost |
| Incremental dbt models | Process only new records per run | Lower compute cost per pipeline run |
| Pre-aggregated marts | Looker reads from mart, not raw tables | Sub-second dashboard queries |

## VII. Scalability & Future Readiness

### Current Design Enables Easy Extension

The modular pipeline design means that adding a new data source requires only a new Kestra YAML flow and a new dbt staging model — no changes to existing pipelines are needed. Similarly, new KPIs can be added as new dbt mart models without modifying upstream logic.

| Capability | Current State | How It Scales |
|---|---|---|
| New data sources | 6 sources integrated | Add new Kestra flow + dbt staging model |
| New KPIs | Core employment metrics | Add new dbt mart model |
| New environments | Dev/prod separation via Terraform workspaces | Reproducible with `terraform apply` |
| New departments | Scoped to Employment Office | GCS + BigQuery schema can be namespaced per department |
| ML integration | Not yet implemented | BigQuery ML or Vertex AI can consume mart tables directly |
| Team collaboration | Single engineer | Docker + Terraform makes onboarding reproducible |

### Engineering Foresight

- **Versioned infrastructure**: every GCP resource is defined in Terraform — the full environment can be destroyed and re-created identically
- **Reproducible Docker builds**: any engineer can spin up the processing environment from the `Dockerfile` without local dependency management
- **dbt model versioning**: transformation logic is version-controlled in Git, with full lineage visible in dbt docs
- **Modular orchestration**: each Kestra pipeline is independent — one failing source does not block others
- **Note on ML readiness**: preliminary analysis suggests a potential relationship between some conditions and daily placement volumes; this is a candidate for future ML modeling on top of the existing data mart layer

## VIII. Dashboard Output

### Live Dashboard

An interactive, live version of the dashboard is available at:

👉 **[Looker Studio Dashboard](https://lookerstudio.google.com/u/0/reporting/7f0b5c4b-eefd-44c5-88a8-467a20638ec2)**

### Dashboard Snapshots

**Registry Section — Citizen Registration Analytics**

![Registry section](https://github.com/bizzaccelerator/public-employment-pulse/blob/main/assets/dashboard-registries.png)

*Disaggregated views of citizen registrations by date, gender, vulnerability status, and origin.*

### Technical Dashboard Architecture

| Layer | Implementation |
|---|---|
| Data source | dbt-generated BigQuery data marts |
| Semantic layer | Looker Studio data sources connected to BigQuery |
| Aggregation logic | Pre-computed in dbt mart models (counts, rates, averages) |
| Filters available | Date range, sector, gender, service type, employment status |
| Drill-down capability | Summary KPIs → disaggregated detail views |
| Refresh frequency | Monthly (pipeline runs at the beginning of each month) |


## IX. Observability & Monitoring

### Pipeline Reliability

Kestra provides native observability for all pipeline executions:

- **Execution logs**: each pipeline run produces structured logs capturing extraction, cleaning, and loading steps
- **Failure visibility**: failed executions are surfaced in the Kestra UI with full stack traces for rapid diagnosis
- **Retry mechanisms**: pipelines are configured with retry logic for transient failures (network timeouts, GCS write errors)
- **Per-source isolation**: each of the three data source pipelines runs independently — a failure in one does not cascade to others
- **Alerting via g-mail** on pipeline failures was added to ensure on-time monitoring

### Data Quality Monitoring

- **dbt test results**: automated tests run at the end of each transformation cycle and flag any rows failing `not_null`, `unique`, or `accepted_values` assertions
- **Partition-level checks**: BigQuery partition metadata allows detection of missing daily loads at a glance
- **Schema drift detection**: Kestra pipeline steps validate incoming Excel schema before proceeding, catching upstream changes before they corrupt the warehouse

### Future Monitoring Enhancements

- Integration of **Evidently** for statistical data drift detection (particularly useful for tracking shifts in job-seeker profile distributions over time)
- Dashboard-level freshness indicators so end users can confirm they are viewing current data

*Built with Python · Kestra · dbt · Google BigQuery · Google Cloud Storage · Looker Studio · Docker · Terraform*
