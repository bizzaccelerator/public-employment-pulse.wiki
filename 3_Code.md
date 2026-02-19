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
