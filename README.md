# Lakehouse Platform

Multi-cloud data lakehouse platform built on Apache Iceberg, with Snowflake/BigQuery as the query engine and dbt for transformations.

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌───────────────┐
│  S3 (AWS)   │◄────│  Snowflake   │────►│  GCS (GCP)    │
│  Iceberg    │     │  Query Engine│     │  Iceberg      │
└──────┬──────┘     └──────┬───────┘     └───────┬───────┘
       │                   │                     │
  Glue Catalog        dbt-snowflake        BigLake Metastore
  (Iceberg meta)      (transforms)         (Iceberg meta)
```

### Components
- **Storage**: AWS S3 and GCP GCS buckets for Iceberg table data
- **Table Format**: Apache Iceberg — open, high-performance format with schema evolution and time travel
- **Metastore**: AWS Glue Catalog (AWS) and BigLake Metastore (GCP) for Iceberg metadata
- **Query Engine**: Snowflake with external volumes reading Iceberg tables
- **Transformations**: dbt (dbt-snowflake adapter) with staging/intermediate/marts layers
- **Infrastructure**: Terraform with separate root modules per cloud
- **CI/CD**: GitHub Actions for terraform plan/apply and dbt test/run

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.5
- [dbt-core](https://docs.getdbt.com/docs/core/installation-overview) with dbt-snowflake adapter
- AWS CLI configured with appropriate credentials
- GCP CLI (`gcloud`) configured with appropriate credentials
- Snowflake account with appropriate permissions

## Terraform Cloud

This project uses [Terraform Cloud](https://app.terraform.io) (free tier) as the remote backend for state management and plan/apply execution. GitHub Actions authenticates to Terraform Cloud using a Team API token.

### Setup

1. **Create a Terraform Cloud organization** and two workspaces: `lakehouse-aws` and `lakehouse-gcp`
2. **Create a team** (e.g., "github-actions") with **Write** access to both workspaces
3. **Generate a Team API token** from the team settings page
4. **Add the token** as a GitHub repository secret named `TF_API_TOKEN`
5. **Set cloud provider credentials** (AWS keys, GCP service account key) as environment variables in each Terraform Cloud workspace — these are used during remote runs

### Backend Configuration

Each root module uses the `cloud` block to connect to Terraform Cloud:

```hcl
# terraform/aws/main.tf
terraform {
  cloud {
    organization = "your-org-name"
    workspaces {
      name = "lakehouse-aws"
    }
  }
}

# terraform/gcp/main.tf
terraform {
  cloud {
    organization = "your-org-name"
    workspaces {
      name = "lakehouse-gcp"
    }
  }
}
```

### GitHub Actions Integration

The CI/CD pipeline uses the `hashicorp/setup-terraform` action with the `TF_API_TOKEN` secret. When a run is triggered from GitHub Actions, Terraform Cloud executes the plan/apply remotely.

| Secret | Description |
|---|---|
| `TF_API_TOKEN` | Terraform Cloud Team API token |

> **Note:** Cloud provider credentials (AWS, GCP) are configured as workspace environment variables in Terraform Cloud, not as GitHub Actions secrets.

### Free-Tier Limits

Terraform Cloud's free tier supports up to **500 managed resources** across the organization. Both the AWS and GCP workspaces share this pool.

## Quick Start

```bash
# Install dependencies
./scripts/setup_local.sh

# Validate all configs
./scripts/validate.sh

# Deploy AWS infrastructure
cd terraform/aws
terraform init && terraform plan

# Deploy GCP infrastructure
cd terraform/gcp
terraform init && terraform plan

# Run dbt
cd dbt
dbt deps && dbt run
```

## Project Structure

```
├── terraform/
│   ├── aws/          # S3, Glue Catalog, IAM, Snowflake integration
│   └── gcp/          # GCS, BigLake Metastore, IAM, Workload Identity Federation
├── dbt/              # dbt project (staging / intermediate / marts)
├── .github/workflows # CI/CD pipelines
└── scripts/          # Local dev utilities
```
