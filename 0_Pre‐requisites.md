# 📦 Data Engineering Project Prerequisites: Your Setup Checklist
Before diving into the Data Engineering project, you'll need to complete three essential setup steps. This guide will walk you through each one to ensure you're ready for the journey ahead.

### What You'll Need to Get Started
To successfully launch The DE project, you must have these three components properly configured:

- I. Google Cloud Platform Foundation: Set up and secure your GCP account with proper project configuration, billing, and security measures.
- II. Terraform Installation: Install Terraform to manage your cloud infrastructure as code, enabling consistent and reproducible deployments.
- III. Google Cloud CLI Setup: Install and configure the Google Cloud CLI (gcloud) to interact with GCP services directly from your command line.

### Ready to Begin?
Follow the detailed instructions below for each prerequisite. Complete them in order, as each step builds upon the previous one. Once finished, you'll have a solid foundation for building robust pipelines on Google Cloud Platform.

# I. GCP Account & Project Setup

Set up a GCP account with billing enabled and create a dedicated project for your data workloads. 

```
This instructions are useful by the time of publishing. 
```

## Step 1: Create Your Google Account
If you don't already have a Google account, you'll need one first:

1. Visit Google Account Creation: Go to https://accounts.google.com/signup
2. Choose Account Type: Select "For personal use" (you can always upgrade later)
3. Fill Out Information:
> - Enter your first and last name
> - Choose a username (this becomes your email: [username@gmail.com](mailto:username@gmail.com))
> - Create a strong password (use a mix of letters, numbers, symbols)
> - Confirm your password

4. Verify Your Identity: Google will ask for a phone number to send a verification code
5. Complete Setup: Add recovery email (optional but recommended) and accept terms

> Pro Tip: Use a dedicated email for professional/cloud work rather than your personal Gmail if you plan to do serious Data engineering work.

## Step 2: Sign Up for Google Cloud Platform

1. Navigate to GCP: Go to https://cloud.google.com/
2. Click "Get Started for Free": This gives you $300 in free credits for 90 days
3. Sign In: Use the Google account you just created (or your existing one)
4. Accept Terms: Read and accept the Google Cloud Platform Terms of Service
5. Choose Account Type:
> - Individual: For personal projects or learning
> - Company: If you're setting this up for business use
6. Verify Your Identity: You'll need to provide:
> - Country/region
> - Phone number for SMS verification
> - Valid credit/debit card (for identity verification - you won't be charged during free trial)

Important: Even with free credits, Google requires payment info to prevent abuse and verify identity.

## Step 3: Set Up Billing Account

1. Access Billing: In the GCP Console, go to the hamburger menu (☰) > Billing
2. Create Billing Account:
> - Click "Create Account"
> - Enter billing account name (e.g., "My DE Projects")
> - Confirm your payment method
> - Set up billing alerts (recommended: 50%, 90%, 100% of budget)

4. Set Budget Alerts:
> - Go to Budgets & Alerts
> - Click "Create Budget"
> - Set a monthly limit (start with $50-100 for learning projects)
> - Configure email notifications at 25%, 50%, 75%, and 90%

Why This Matters: Billing accounts control spending across all your projects. Setting budgets prevents unexpected charges while learning.

## Step 4: Create Your Organization (Optional)
**For Enterprises or Teams:**
1. Go to Resource Manager: In GCP Console > IAM & Admin > Manage Resources
2. Create Organization:
> - You need a Google Workspace or Cloud Identity account
> - Follow the domain verification process
> - This provides centralized control over multiple projects

For Individual/Small Projects: Skip this step and work at the project level.

## Step 5: Security Baseline (Critical - Do This Immediately!)
### Enable 2-Factor Authentication (2FA)**

1. Go to Google Account Settings: https://myaccount.google.com/security
2. Click "2-Step Verification": Follow the setup wizard
3. Add Multiple Methods:
> - Authenticator app (Google Authenticator, Authy)
> - Backup phone number
> - Backup codes (print and store safely)

### Set Up Account Recovery
1. Add Recovery Email: Different from your main account email
2. Add Recovery Phone: Alternative phone number
3. Create Security Questions: Choose memorable but not easily guessable answers

### Configure GCP-Specific Security
1. Enable Security Command Center (if using organization):
> - Go to Security > Security Command Center
> - Enable the service to monitor security findings
2. Set Up Cloud Audit Logs:
> - Go to IAM & Admin > Audit Logs
> - Enable Admin Read, Data Read, and Data Write for critical services
> - This tracks who did what in your account
3. Configure IAM Policies:
> - Go to IAM & Admin > IAM
> - Remove unnecessary permissions from default service accounts
> - Never use primitive roles (Owner, Editor, Viewer) in production
4. Enable OS Login (for VM access):
> - Go to Compute Engine > Metadata
> - Add key: enable-oslogin with value: TRUE
> - This replaces SSH key management with IAM-based access

### Additional Security Measures
1. Set Up Billing Anomaly Detection:
> - Go to Billing > Budgets & Alerts
> - Enable anomaly detection to catch unusual spending patterns
2. Configure Security Notifications:
> - Go to IAM & Admin > Settings
> - Enable email notifications for policy changes
3. Review Default Settings:
> - Check that APIs are only enabled when needed
> - Verify firewall rules are restrictive by default
> - Ensure Cloud Storage buckets are not publicly accessible

## Common Mistakes to Avoid

- Using Personal Email for Business: Create separate accounts for professional use
- Skipping 2FA: Your account controls potentially expensive cloud resources
- Not Setting Budget Alerts: Cloud costs can escalate quickly while learning
- Using Default Service Account Keys: Never download and use default service account JSON keys
- Making Resources Public: Always start with private/restricted access and open up only as needed

## What's Next?
After completing these steps, you'll have:

- A secure Google Cloud account with proper authentication
- Billing set up with budget monitoring
- Basic security controls in place
- Foundation ready for creating your DE project

The next step would be creating your first project and enabling the specific APIs needed for DE work (which we can cover next if you'd like).
Remember: Security isn't a one-time setup. Regularly review your settings, monitor billing alerts, and keep your recovery information updated.


# II. Install Terraform (≥ 1.6.0)

## Why Terraform?

Terraform is an Infrastructure as Code (IaC) tool.
We use it because it:
- Ensures consistent, reproducible deployments of GCP resources.
- Manages infra in a declarative way (just define, and Terraform ensures the state matches).
- Allows version control of infrastructure (your *.tf files).
- Works with modules (our repo has modules for MLflow, Kestra, GCS, etc.).

## How to Install in Windows?

The recommended mechanism is installing terraform by using a terraform binary file through WSL. It can be done by following this steps:

### Part 1: Installing and Configuring WSL

**Step 1: Check Windows Version**
You need Windows 10 version 2004+ (Build 19041+) or Windows 11.
To check your version:
1. Press `Win + R`
2. Type `winver` and press Enter
3. Check the version number

**Step 2: Install WSL**
Open PowerShell or Command Prompt as Administrator:
1. Right-click Start menu
2. Select "Windows Terminal (Admin)" or "PowerShell (Admin)"

Then Run:
```
wsl --install
```

This installs:

- WSL 2
- Ubuntu (default distribution)
- Virtual Machine Platform

Restart your computer when prompted.