# Multi-Environment Stages Example (`examples/multi-environment-stages/`)

Demonstrates scaling Terraform across `dev` → `staging` → `prod` using `terraform/stages/deploy-environments.yml`.

## Why Use This Pattern?

- **DRY (Don't Repeat Yourself)**: Instead of copying `plan.yml` and `apply.yml` three times, environments are declared as a clean YAML list.
- **Built-in promotion & governance**: Each environment declares its `dependsOn` chain, and `prod` sets `approvalRequired: true` to insert a `ManualValidation@1` gate between `Plan_prod` and `Apply_prod`.

## How It Works

1. `SecurityScan` (`terraform/stages/scan.yml`) runs `TFLint`, `Trivy`, `Checkov`, and `Gitleaks` once across the repository.
2. `deploy-environments.yml` loops over `environments` (`${{ each env in parameters.environments }}`) and generates:
   - `Plan_dev` → `Apply_dev`
   - `Plan_staging` → `Apply_staging`
   - `Plan_prod` → `Approval_prod` → `Apply_prod`
3. Uses `backendAzureRmUseEntraIdForAuthentication: true` so state access relies on Entra ID RBAC rather than storage account keys.
