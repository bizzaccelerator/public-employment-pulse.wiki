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

![Secrets](https://github.com/bizzaccelerator/public-employment-pulse/blob/development/assets/kv_credentials.png)

### Step 1: Access Your Kestra Instance

Navigate to your Kestra orchestrator running on the Google VM you deployed earlier or clicking to the _"kestra_url"_ obtained in the ternimal above. The service running should look like this:

![kestra](https://github.com/bizzaccelerator/public-employment-pulse/blob/development/assets/kestra_dashboard.png)

### Step 2: Create Workflow Definitions

Now, is the time to upload the [workflows](https://github.com/bizzaccelerator/public-employment-pulse/tree/development/code_used/workflows). In order to create the workflows, you may upload the yaml files using the `Import` or you copy and paste individual files using the _create_ button at `flow` section:

![create_workflow_illustration](https://github.com/bizzaccelerator/public-employment-pulse/blob/development/assets/workflow_creation.png)

Define your ML workflows using Kestra's YAML-based flow definitions as:

The `data_mlops_workflow_modular.yaml` runs the main flow. 

- Configure data source connections. Whether the original dataset from kaggle or the synthetic data from gcs. 
- Define training job parameters and resource requirements.
- Running the Training subflow - handles all model types.
- Running the Deployment subflow - handles comparison, registration, and deployment.

This main workflow is set in kestra as:

![main_workflow_topology](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/topology_main_workflow.png)

The `Training subflow` is recruted by the main workflow to: 

- Set up MLflow experiment tracking integration.
- Train the model of interest.
- Implement model validation gates and approval processes.

This training subflow is set in kestra as:

![training_subflow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/topology_train_subflow.png)

The `Deployment subflow` is recruted by the main workflow to: 

- Create model promotion logic from registry.
- Configure deployment targets (staging/production).
- Creation of artifacts.
- Loading service artifacts into cloud.

This Deployment subflow is set in kestra as:

![deployment_subflow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/topology_deployment_subflow.png)

The `Monitoring workflow` runs the monitoring flow. This,

- Calls for model already in production.
- Creates reports in evidently.
- Compares performance of the system (dataset drift, model drift, etc.)
- Handles alerts. 

This Monitoring workflow is set in kestra as:

![monitoring_workflow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/topology_monitoring_subflow.png)

### Step 3: Upload Supporting Python Scripts

Load the [Python files](https://github.com/bizzaccelerator/corn-yield-prediction/tree/main/scripts/support_scripts) that contain your actual ML logic and utility functions. 
