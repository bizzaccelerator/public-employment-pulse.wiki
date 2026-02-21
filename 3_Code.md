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



### Step 3: Upload Supporting Python Scripts

Load the [Python files](https://github.com/bizzaccelerator/public-employment-pulse/tree/main/code_used/snippets_support) that contain your actual ML logic and utility functions. 
