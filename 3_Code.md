# 🚀 Get the project to life: Connecting Your Tools and having them running

### Bringing Your DE Components Together

Now that your GCP infrastructure is deployed and tested, it's time to orchestrate your data management workflows. This section focuses on configuring and using Kestra as your central workflow orchestrator, seamlessly connecting your data ingestion and storage components.

### Why This Architecture Works
This setup leverages the strengths of each platform:

- **Kestra on VM:** Provides persistent workflow execution with full control over compute resources and local storage
- **Postgres on Cloud SQL:** Offers routine database administration tasks for staging area
- **PgAdmin on Cloud run:** administration and development platform for PostgreSQL database set

### The Power of Orchestrated DE workflows
With Kestra orchestrating your workflows, you'll achieve:

- Automated DE Pipelines: From data preprocessing to storage
- Seamless Tool Integration: All components working together harmoniously
- Reliable Execution: Built-in retry logic and failure handling
- Audit Trail: Complete visibility into workflow execution history
- Resource optimization: Smart scheduling and resource allocation ensure compute resources are used efficiently

## Ready to Orchestrate Your DE Workflows?

To access the available resources you can run the following instruction:
```bash
terraform output
```
Then, you will get an output like this from terminal:
![terminal_outputs](https://github.com/bizzaccelerator/public-employment-pulse/blob/main/assets/terminal.png)

### Creating permanent buckets
Permanent storage buckets are provisioned prior to running the data management workflows to support future data access. The monthly cleaned raw data is stored in a Google Cloud Storage (GCS) bucket at:

```bash
gsutil mb gs://employment-agency-operational-data
```

## I. The Core of Your Data Engineering: Orchestration, Automation, and Workflow Management with The Orchestrator

In this section, you’ll find an overview of how the orchestrator serves as the backbone of the data engineering solution—coordinating workflows, automating processes, and ensuring smooth integration across datasets, pipelines, and cloud resources. It highlights the role of orchestration in turning raw data into reliable, actionable insights.

### Overview: What You'll Build
You're about to create the core automation that drives your DE pipelines:

### Step 0: Set the information 

Before running the workflows, please register the following credentials:

![Secrets](https://github.com/bizzaccelerator/public-employment-pulse/blob/main/assets/kv_credentials.png)

### Step 1: Access Your Kestra Instance

Navigate to your Kestra orchestrator running on the Google VM you deployed earlier or clicking to the _"kestra_url"_ obtained in the ternimal above. The service running should look like this:

![kestra](https://github.com/bizzaccelerator/public-employment-pulse/blob/main/assets/kestra_dashboard.png)

### Step 2: Create Workflow Definitions

Now, is the time to upload the [workflows](https://github.com/bizzaccelerator/public-employment-pulse/tree/main/code_used/workflows). In order to create the workflows, you may upload the yaml files using the `Import` or you copy and paste individual files using the _create_ button at `flow` section:

![create_workflow_illustration](https://github.com/bizzaccelerator/public-employment-pulse/blob/main/assets/workflow_creation.png)

Define your DE workflows using Kestra's YAML-based flow definitions as:

The `loading_registry_data.yaml`. This workflow processes monthly registries of job-seeking candidates, transforming raw data into Excel files and then into semi-curated Parquet files.

This main workflow is set in kestra as:

![example_workflow_topology](https://github.com/bizzaccelerator/public-employment-pulse/blob/main/assets/workflow_topology.png)

**All workflows must be documented and executed individually.** Each YAML file represents a distinct process, and the steps outlined for one workflow should be repeated systematically for every other workflow in the project. This ensures consistency, traceability, and completeness across the entire data engineering solution, allowing each pipeline to be validated and maintained independently while contributing to the overall orchestration.

### Step 3: Upload Supporting Python Scripts

Load the [Python files](https://github.com/bizzaccelerator/public-employment-pulse/tree/main/code_used/snippets_support) that contain your actual ML logic and utility functions. 

## II. Bringing Your Data to Life: Visualization and Reporting with Looker Studio

In this section, you'll find an overview of how Looker Studio serves as the visualization layer of the data engineering solution—connecting directly to the curated BigQuery tables produced by the pipeline, and turning processed data into an interactive, shareable dashboard. It highlights the role of reporting in making the insights accessible to end users without requiring direct access to the underlying infrastructure.

### Overview: What You'll Build

You're about to connect your BigQuery data warehouse to Looker Studio and create the reporting layer that makes your pipeline's output actionable:

### Step 0: Verify Prerequisites

Before creating the dashboard, confirm the following are in place:

- Your Google account has access to [[Looker Studio](https://lookerstudio.google.com/)](https://lookerstudio.google.com/)
- The pipeline has been executed at least once and data is available in BigQuery
- Your account holds at minimum the `BigQuery Data Viewer` and `BigQuery Job User` IAM roles on your GCP project

### Step 1: Create a New Report

Navigate to [https://lookerstudio.google.com/](https://lookerstudio.google.com/) and sign in with your Google account. On the home screen, click **"Create"** → **"Report"**. You will immediately be prompted to add a data source. Proceed to Step 2.

### Step 2: Connect Your BigQuery Tables

In the data source connector panel, search for and select **"BigQuery"**. If prompted, authorize Looker Studio to access your Google Cloud project. Then navigate through the selector:

- **Project** → select your GCP project ID (e.g., `public-employment-pulse`)
- **Dataset** → select the dataset that holds your processed tables
- **Table** → select the specific table you want to visualize

Click **"Add"** → **"Add to Report"** to confirm.

> 💡 **Custom Query option:** Instead of pointing to a single table, you can write SQL directly. In the connector panel, click **"Custom Query"**, select your billing project, and enter your query. This is useful if you want to pre-aggregate or filter data before it reaches the visualization layer.

**All BigQuery tables feeding the dashboard must be connected individually.** Each table represents a distinct data product from the pipeline, and the connection steps outlined above should be repeated for every table you wish to visualize. This ensures each data source is properly configured, with correct field types and naming, and can be maintained independently within the report.

### Step 3: Add Additional Tables and Blend Data

Your report can pull from multiple BigQuery tables simultaneously. To add a second (or third) table, go to **"Resource"** → **"Manage added data sources"** → **"Add a data source"** and repeat the connector steps above for each additional table.

If you need to join data across tables within Looker Studio, use the **Data Blending** feature:

1. Select a chart in your report and click **"Blend data"** in the right-hand panel.
2. Add the BigQuery sources you want to join, define the join keys (e.g., a shared date or category field), and choose the join type (left, inner, etc.).
3. Click **"Save"** to apply.

> 💡 For complex joins, it is generally better to handle them upstream in BigQuery using SQL and expose a single clean table to Looker Studio, rather than blending inside the report.

### Step 4: Build the Dashboard

With your data connected, you can start building visuals using the **Insert** menu to add charts—time series, bar charts, scorecards, pivot tables, geo maps, and more. Drag fields from the right-hand **Data** panel into each chart's **Dimension** and **Metric** slots. Add interactive filters via **"Add a control"** (date range pickers, dropdown selectors) so viewers can explore the data without editing the report. Apply a consistent visual style through **"Theme and Layout"** in the top toolbar.

### Step 5: Share the Dashboard

Once your dashboard is ready, click **"Share"** in the top-right corner:

- **For specific collaborators:** enter their email addresses and assign the **Viewer** or **Editor** role.
- **For public access:** under "Manage access", change the link setting to **"Anyone with the link"** → **Viewer**.

Copy the shareable link and add it to this README so others can access the live report directly.

> ⚠️ **Credentials note:** In the data source settings, you can choose between **"Owner's credentials"** (viewers see data without needing their own BigQuery access) or **"Viewer's credentials"** (each viewer must have their own BigQuery permissions). For a public or team-wide dashboard, **Owner's credentials** is the recommended choice.

### Data Refresh

By default, Looker Studio caches BigQuery results for **12 hours**. To adjust this, go to **"Resource"** → **"Manage added data sources"** → edit the BigQuery source → change the **"Data freshness"** setting to your preferred interval (minimum: 1 hour). To trigger an immediate refresh while viewing the report, click the **↻ Refresh data** button in the toolbar.

## Final Remarks

With the workflows defined, the datasets documented, and the orchestration strategy in place, we are fully prepared to execute the project. The foundation has been carefully laid out—ensuring consistency, reliability, and scalability across all processes. From here, the pipelines can run seamlessly, delivering the insights and indicators needed.

**We are all set to run the project.**
