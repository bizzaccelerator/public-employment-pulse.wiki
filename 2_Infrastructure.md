# ☁️ DE GCP Infrastructure: Deploying Your Production-Ready Environment

### Building Your Cloud-Native DE Platform

With your prerequisites complete, it's time to build the core infrastructure that will power your DE operations. This section focuses on deploying a robust, scalable, and secure GCP infrastructure designed specifically for data engineering workloads.

**What You'll Accomplish**
By the end of this section, you'll have a fully functional Data Engineering infrastructure on Google Cloud Platform that includes:

- Secure networking with proper VPC configuration and firewall rules
- Data storage solutions optimized for DE workflows
- Compute resources for data handling and orchestration
- Monitoring and logging for observability and troubleshooting
- CI/CD pipelines for automated testing
- IAM policies following security best practices

**Infrastructure-as-Code Approach**
All infrastructure components are defined using Terraform, ensuring your environment is:

- Reproducible: Deploy identical environments across development, staging, and production
- Version-controlled: Track changes and roll back when needed
- Auditable: Maintain clear documentation of your infrastructure evolution
- Scalable: Easily modify resources as the DE workloads grow

This page contains Terraform code to deploy the infrastructure for the data engineering project on Google Cloud Platform (GCP).

It provisions:

- **Cloud Storage (GCS)**: for data storage.
- **Cloud SQL (PostgreSQL)**: metadata storage Kestra, and staging data before 
- **Cloud Run services:**
> - pg-admin → administration and development platform for PostgreSQL database.
- **IAM roles & service accounts** for secure access.
- **Networking configuration** to expose services.

Take your time with each step, as a properly deployed foundation will support all your future data handling operations seamlessly.

## I. How to Reproduce the Infrastructure

Step-by-step instructions to deploy the complete project's infrastructure using Terraform. This includes environment preparation, configuration customization, and deployment execution with verification steps to ensure everything is working correctly. The infrastructure scheme is:

```
infra_terraform /
|- main.tf
|- variables.tf
|- variables.tfvars
|- outputs.tf
|- modules /
|  |- bigquery/
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |- gcs/
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |- cloudsql_postgres/
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |- pgadmin_cloudrun/
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |- kestra /
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |  |- startup-script.sh
|  |- service_networking/
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |- vpc_connector/
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
```


1. Clone the repo:

```bash
git clone https://github.com/bizzaccelerator/public-employment-pulse.git
```

2. Move to infrastructure directory:

```bash
cd infra_terraform/
```

3. Manually create a bucket for terraform backend storage:
- Go to [Google Cloud Storage](https://console.cloud.google.com/storage/)
- Select _create bucket_.
> - Save the name choosen. Be careful to select the correct region for your bucket.
- Click on _create_.

4. Initialize Terraform:
```python
terraform init  #write the name of the bucket previously created.
```

5. Preview the changes:
```bash
terraform plan -var-file="variables.tfvars"
```

6. Apply the infrastructure:
```bash
terraform apply -var-file="variables.tfvars" -auto-approve
```

### This will provision:

- GCS bucket for data and other artifacts.
- Cloud SQL (Postgres) instance for metadata and staging data.
- Cloud Run service – pgadmin4 (pgadmin==3.2.0) with Docker image from dockerhub.
- Cloud Virtual Machine – Kestra (kestra==0.23.9) with automated migration script.
- IAM roles and service accounts for each service.

### Destruction of resources

In case the project is no longer needed, use this command:
```bash
terraform destroy -var-file="variables.tfvars" -auto-approve
```

## II. How to Test the Deployment

Comprehensive testing procedures to validate your infrastructure deployment. You'll learn to verify connectivity, test service integrations, validate security configurations, and run end-to-end health checks to confirm your environment is production-ready.

- Storage (GCS):
```bash
gsutil ls gs://<your-bucket-name>
```

- Database (Cloud SQL PostgreSQL):
```bash
gcloud sql instances describe <instance-name>
gcloud sql connect <instance-name> --user=postgres
```

- Cloud Run Services:
```bash
gcloud run services list --region=<region>
```
Then, you should see a list like this:

![terminal](https://github.com/bizzaccelerator/public-employment-pulse/blob/development/assets/services.png)

- IAM:
```bash
gcloud iam service-accounts list
```



