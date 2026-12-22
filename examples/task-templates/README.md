# Task Templates Example (`examples/task-templates/`)

Demonstrates composing **atomic task templates** (`infrastructure/tasks/*.yml` and `common/tasks/manual-approval.yml`) directly inside custom jobs.

## Why Use Task Templates?

- You need **maximum flexibility**: custom job definitions, custom `pool` per job, custom `additionalPlanOptions` (e.g., `-var-file="dev.tfvars"`), or running only a specific subset of security tasks (`Checkov`, `Trivy`, `Gitleaks`).

## How It Works

1. **Stage `CustomBuildAndScan`**: A single custom job runs `terraform-installer`, `terraform-fmt`, `terraform-checkov`, `terraform-trivy`, `terraform-gitleaks`, `terraform-init` (with `backendAzureRmUseEntraIdForAuthentication: true`), `terraform-validate`, `terraform-plan`, and `terraform-publish-plan`.
2. **Stage `CustomApproval`**: A dedicated server job (`pool: server` — required by `ManualValidation@1`) calls `common/tasks/manual-approval.yml`.
3. **Stage `CustomApply`**: A `deployment:` job initializes the backend, downloads the saved plan, and runs `terraform-apply`.
