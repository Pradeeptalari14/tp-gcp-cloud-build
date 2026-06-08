# GCP Cloud Build Studio

This repository contains the target configuration and SRE runtime files compiled by the **GCP Cloud Build Studio** dashboard module.

## 🚀 Description
Configure secure continuous build tasks on GCP. Generate cloudbuild.yaml workflows, Artifact Registry push stages, and secrets decrypter triggers.

## 🛠️ Specification Matrix
- **Primary Configuration File**: `//cloudbuild.yaml`
- **Execution Command**: `gcloud builds submit --config=cloudbuild.yaml`
- **Validation Command**: `gcloud builds list`

## 📋 How to Run & Validate

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Pradeeptalari14/tp-gcp-cloud-build.git
   cd tp-gcp-cloud-build
   ```

2. **Run Execution Target:**
   ```bash
   gcloud builds submit --config=cloudbuild.yaml
   ```

3. **Verify Runtime Stability:**
   ```bash
   gcloud builds list
   ```

## 🔐 Security & Best Practices
* **Secret Isolation**: Use organization-level secrets (or SSM parameter hooks) rather than hardcoded environment variables inside files.
* **Pull Request Lifecycles**: Protect default branch merges with validation checks before merging code changes.
