# Terraform Pipeline Templates

This folder contains reusable Azure DevOps YAML templates for **Terraform on Azure**, split into three composable layers:

- [`tasks/`](tasks/README.md) — Atomic step-level templates (`init`, `plan`, `apply`, `tflint`, `trivy`, `checkov`, `gitleaks`, `manual-approval`).
- [`jobs/`](jobs/README.md) — Cohesive job-level templates (`tfscan`, `tfplan`, `tfapply`, `manual-approval`).
- [`stages/`](stages/README.md) — End-to-end stage templates (`scan`, `plan`, `manual-approval`, `apply`, `deploy-environments`).

## Why Layered Templates?

1. **Zero duplication**: Task logic (like `TerraformTask@5` inputs or scanner flags) lives in one place.
2. **Adopt at any granularity**:
   - Use **stages** for standardized `Scan → Plan → Approval → Apply` pipelines.
   - Use **jobs** when you need custom stage names or extra jobs (e.g., smoke tests) in the same stage.
   - Use **tasks** when you need custom job definitions or custom steps interleaved with Terraform commands.
3. **Plan-once, apply-saved-plan**: `tfplan` saves a binary `tfplan` artifact and `tfapply` applies that exact artifact, preventing drift between review and deployment.

## How to Use

Reference this repository via `resources.repositories` in your workload repo and call any layer:

```yaml
- template: infrastructure/stages/plan.yml@pipelineTemplates
  parameters:
    serviceConnection: 'sc-azure-workload-dev'
    backendServiceConnection: 'sc-azure-tfstate-shared'
    backendResourceGroupName: 'rg-tfstate-shared-eus-001'
    backendStorageAccountName: 'sttfstatesharedeus001'
    backendContainerName: 'tfstate'
    backendKey: 'workload-dev.terraform.tfstate'
    backendAzureRmUseEntraIdForAuthentication: true
```
