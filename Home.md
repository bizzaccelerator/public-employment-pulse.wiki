# 🏙️ Public Employment Pulse project wiki!

*What does it take to connect thousands of job seekers with real opportunities — at city scale, in real time?*

Welcome to the documentation hub of this **Data Engineering project** — a comprehensive guide that walks you through the complete lifecycle of building, deploying, and maintaining a data-driven solution. This wiki is designed to help you understand not only how the system works, but also why each component and decision matters.

**Public Employment Pulse** is a production-grade, end-to-end data engineering solution built for the Employment and Inclusive Development Office of the Mayor's Office of Barranquilla, Colombia. It transforms six siloed, staff-maintained Excel registries into a live, cloud-powered analytics platform — cutting reporting time from days to minutes and putting reliable insights in the hands of 40+ public servants.

Here, you’ll find a clear roadmap that takes you from the foundational setup to the final analytical insights. Whether you are a data scientist, engineer, or policymaker interested in the project’s impact, this documentation aims to provide transparency, clarity, and practical understanding of every stage in the process.

The wiki is structured to help you navigate efficiently though:

- _Pre‐requisites:_ Learn what you need to get started — tools, environments, and configurations.
- _About the Data:_ Explore the dataset, its structure, and the insights that drive the model.
- _Infrastructure Deployment:_ Discover how cloud and containerized resources are provisioned and managed.
- _Running the Project:_ Follow detailed instructions to execute pipelines, train models, and reproduce results.
- _Results and Impact:_ Review model performance, monitoring dashboards, and evaluation metrics.

Together, these sections form a cohesive narrative of how modern Data Management practices transform raw data into actionable intelligence — from concept to deployment, and from deployment to continuous improvement.

Start exploring and discover how each element contributes to a robust, automated, and scalable data engineering workflow.

![Tech Architecture](https://github.com/bizzaccelerator/public-employment-pulse/raw/main/assets/OIDP_DE_GCP.gif)

## The Problem Worth Solving

Managers at Barranquilla's Public Employment Center were flying blind. Reporting took **3–5 days of manual work**. KPIs varied across teams. Error rates on raw data exceeded 15%. And decision-making relied on stale spreadsheets — especially problematic when serving vulnerable populations who can't afford delays.

The challenge: design a system that makes the right data available to the right people at the right time, automatically.

## The Solution

Six operational data sources — citizen registrations, job placements, psychological support sessions, vacancy postings, company records, and candidate submissions — flow through a fully automated, cloud-native pipeline:

```
SharePoint (Excel) → Python extraction → Parquet on GCS
    → Kestra orchestration → BigQuery staging
    → dbt transformation → Looker Studio dashboard
```

Every component earns its place. **Parquet** compresses columnar data for fast ingestion. **BigQuery** partitions by transfer date so queries scan only what they need. **dbt** enforces testing, documentation, and modular reuse. **Kestra** orchestrates each pipeline independently so one failure never blocks the rest. **Terraform** provisions the entire GCP environment as version-controlled code — reproducible in a single command.

## The Stack

| Layer | Tool |
|---|---|
| Cloud | Google Cloud Platform |
| Data Lake | Cloud Storage (GCS) |
| Data Warehouse | BigQuery |
| Orchestration | Kestra 0.23.9 |
| Transformation | dbt |
| Visualization | Looker Studio |
| Containerization | Docker |
| Infrastructure as Code | Terraform |
| Language | Python |

## The Data

Six XLSX source files, updated monthly by agency staff, covering ~37,000+ records across job seekers, employers, and placement activities — some collected since 2013.

| Dataset | Records | Key Insight |
|---|---|---|
| Citizen Registrations | ~16,800 | ~800 new/month |
| Job Placement Orientation | ~4,700 | Psychologist-led sessions |
| SISE Indicators | ~4,600 | National system crosswalk |
| Vacancy Postings | ~1,700 | Job supply by sector |
| Companies Registered | ~1,275 | Employer demand tracking |
| Candidates Submitted | ~8,100 | Placement pipeline |

Full schema and data dictionary: [📖 Wiki — 1. Data](https://github.com/bizzaccelerator/public-employment-pulse/wiki/1_Data)

## Reproduce It

### Prerequisites

Three things to set up before anything else: a **GCP account** (with billing and APIs enabled), **Terraform ≥ 1.6**, and the **gcloud CLI**. Full setup guide: [📖 Wiki — 0. Prerequisites](https://github.com/bizzaccelerator/public-employment-pulse/wiki/0_Pre%E2%80%90requisites)

### Deploy the Infrastructure

```bash
git clone https://github.com/bizzaccelerator/public-employment-pulse.git
cd infra_terraform/
terraform init
terraform apply -var-file="variables.tfvars" -auto-approve
```

This provisions a GCS bucket, a Cloud SQL (PostgreSQL) instance, a pgAdmin Cloud Run service, a Kestra VM, and all IAM roles. Tear it all down just as easily with `terraform destroy`. Full walkthrough: [📖 Wiki — 2. Infrastructure](https://github.com/bizzaccelerator/public-employment-pulse/wiki/2_Infrastructure)

### Run the Pipelines

Once infrastructure is up, access Kestra at the URL output by Terraform, register credentials as KV secrets, then upload the [YAML workflow definitions](https://github.com/bizzaccelerator/public-employment-pulse/tree/main/code_used/workflows). Each source gets its own independent pipeline — one failing source never blocks the rest.

With pipelines complete, connect BigQuery tables to Looker Studio and build your dashboard. Full guide: [📖 Wiki — 3. Running the Project](https://github.com/bizzaccelerator/public-employment-pulse/wiki/3_Code)

## The Results

| What changed | Before | After |
|---|---|---|
| Reporting cycle | ~24 hours manual | < 5 minutes automated |
| Data sources unified | 0 (siloed) | 6 integrated |
| Data accuracy | ~85% | ~98% |
| Dashboard access | None | Live, web, any device |
| Infrastructure | Manual clicks | Terraform IaC |

**90% reduction in reporting time. 13-point accuracy gain. One source of truth.**

Managers can now spot spikes in job-seeker registrations or drops in placement rates the same day they happen — and make resource decisions based on evidence, not instinct.

Full results, engineering trade-offs, and optimization decisions: [📖 Wiki — 4. Results](https://github.com/bizzaccelerator/public-employment-pulse/wiki/4_Results)

## Live Dashboard

👉 **[Open in Looker Studio](https://lookerstudio.google.com/u/0/reporting/7f0b5c4b-eefd-44c5-88a8-467a20638ec2)**

[![Dashboard](https://github.com/bizzaccelerator/public-employment-pulse/raw/main/assets/dashboard-main.png)](https://lookerstudio.google.com/u/0/reporting/7f0b5c4b-eefd-44c5-88a8-467a20638ec2)

## Documentation

| | |
|---|---|
| [0. Prerequisites](https://github.com/bizzaccelerator/public-employment-pulse/wiki/0_Pre%E2%80%90requisites) | GCP, Terraform, gcloud setup |
| [1. Data](https://github.com/bizzaccelerator/public-employment-pulse/wiki/1_Data) | Datasets, schemas, data dictionary |
| [2. Infrastructure](https://github.com/bizzaccelerator/public-employment-pulse/wiki/2_Infrastructure) | Terraform modules and deployment |
| [3. Running the Project](https://github.com/bizzaccelerator/public-employment-pulse/wiki/3_Code) | Kestra pipelines and Looker Studio |
| [4. Results](https://github.com/bizzaccelerator/public-employment-pulse/wiki/4_Results) | Impact metrics and engineering decisions |
