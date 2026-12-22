# Infrastructure PR Validation Example (`examples/infra/pr-validation/`)

Ready-to-use Pull Request validation pipeline for Terraform repositories.

## Why Use This Pattern?
- **Fast, safe PR feedback**: Runs formatting, linting (`TFLint`), security/policy/secret scans (`Trivy`, `Checkov`, `Gitleaks`), and `terraform plan`—**never `apply`**.
- **Variable-driven**: All environment paths, service connections, and backend values live in `variables:` (or an Azure DevOps Variable Group like `vg-infra-dev`) so you only edit one block.

## How to Use
1. Copy [`azure-pipelines.yml`](azure-pipelines.yml) into your Terraform repository.
2. Update the `variables:` block (or create `vg-infra-dev` in Azure DevOps Pipelines → Library and uncomment `- group: vg-infra-dev`).
3. Configure this pipeline as a **Build Validation** branch policy on `main` in Azure DevOps.
