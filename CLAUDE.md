# CLAUDE.md — Lakehouse Platform

## Project Overview
Multi-cloud data lakehouse platform using Apache Iceberg on AWS (S3 + Snowflake) and GCP (GCS + BigQuery + BigLake). Infrastructure managed by Terraform. Transformations managed by dbt.

## Repository Structure
- `terraform/aws/` — AWS infrastructure (S3, Glue Catalog, IAM, Snowflake integration)
- `terraform/gcp/` — GCP infrastructure (GCS, BigLake Metastore, IAM, Workload Identity Federation)
- `dbt/` — dbt project for transformations (dbt-snowflake adapter)
- `.github/workflows/` — CI/CD pipelines
- `scripts/` — Local development utilities

## Key Commands

### Terraform (AWS)
```bash
cd terraform/aws
terraform init
terraform plan -var-file=terraform.tfvars
terraform apply -var-file=terraform.tfvars
```

### Terraform (GCP)
```bash
cd terraform/gcp
terraform init
terraform plan -var-file=terraform.tfvars
terraform apply -var-file=terraform.tfvars
```

### dbt
```bash
cd dbt
dbt deps
dbt run
dbt test
dbt compile
```

### Validation
```bash
./scripts/validate.sh
```

## Conventions

### Terraform
- Modules follow: main.tf, variables.tf, outputs.tf pattern
- All resources must have `environment` and `project_name` tags/labels
- Separate root modules per cloud provider (no cross-credential dependencies)
- Provider versions pinned with `~>` constraints

### dbt
- Models follow staging/intermediate/marts layering
- Staging models: views, 1:1 with source, prefix `stg_`
- Intermediate models: ephemeral, prefix `int_`
- Mart models: tables (Iceberg), prefix `mart_`
- YAML files use `_<layer>__models.yml` and `_<layer>__sources.yml` naming
- SQL style: lowercase keywords, trailing commas, CTEs over subqueries

## Sensitive Files — Do Not Commit
- `*.tfvars` (use `*.tfvars.example` for templates)
- `profiles.yml` (use `profiles.yml.example`)
- `.env` files
- Service account keys
