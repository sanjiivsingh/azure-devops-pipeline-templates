# Infrastructure Tasks (`infrastructure/tasks/`)

Atomic `steps:` templates for Terraform CLI operations, security/lint scanners, plan artifact handling, and manual approval.

## Why Use Task Templates Directly?

- You need **full control** over job names, agent pools, conditions, or custom scripts between Terraform steps.
- You want to run a specific scanner (e.g., only `terraform-checkov.yml` and `terraform-gitleaks.yml`) inside an existing job.

## Available Tasks

| Template | Purpose | Key Parameters |
|---|---|---|
| [`terraform-installer.yml`](terraform-installer.yml) | Installs a pinned Terraform CLI version | `terraformVersion` |
| [`terraform-fmt.yml`](terraform-fmt.yml) | Enforces `terraform fmt -check -recursive` | `workingDirectory` |
| [`terraform-init.yml`](terraform-init.yml) | Initializes `azurerm` backend | `backendServiceConnection`, `backendResourceGroupName`, `backendStorageAccountName`, `backendContainerName`, `backendKey`, `backendAzureRmUseEntraIdForAuthentication`, `additionalInitOptions` |
| [`terraform-validate.yml`](terraform-validate.yml) | Runs `terraform validate` | `workingDirectory` |
| [`terraform-plan.yml`](terraform-plan.yml) | Generates a saved binary plan (`tfplan`) | `serviceConnection`, `workingDirectory`, `planFile`, `additionalPlanOptions` |
| [`terraform-publish-plan.yml`](terraform-publish-plan.yml) | Publishes `tfplan` as a pipeline artifact | `planFile`, `artifactName` |
| [`terraform-download-plan.yml`](terraform-download-plan.yml) | Downloads `tfplan` in the Apply job | `artifactName`, `downloadPath` |
| [`terraform-apply.yml`](terraform-apply.yml) | Applies the saved `tfplan` | `serviceConnection`, `workingDirectory`, `planFile` |
| [`terraform-destroy.yml`](terraform-destroy.yml) | Destroys Terraform-managed resources (`-auto-approve`) | `serviceConnection`, `workingDirectory`, `additionalDestroyOptions` |
| [`terraform-tflint.yml`](terraform-tflint.yml) | Runs TFLint (`--init` + recursive JSON) | `workingDirectory`, `failOnIssues`, `reportDirectory` |
| [`terraform-trivy.yml`](terraform-trivy.yml) | Runs Trivy IaC config scan (JSON) | `workingDirectory`, `failOnIssues`, `severity`, `reportDirectory` |
| [`terraform-checkov.yml`](terraform-checkov.yml) | Runs Checkov policy/compliance scan (JSON) | `workingDirectory`, `failOnIssues`, `framework`, `skipChecks`, `checks`, `additionalOptions`, `reportDirectory` |
| [`terraform-gitleaks.yml`](terraform-gitleaks.yml) | Runs Gitleaks secret detection (JSON) | `workingDirectory`, `failOnIssues`, `additionalOptions`, `reportDirectory` |
| [`manual-approval.yml`](manual-approval.yml) | Runs `ManualValidation@1` | `notifyUsers`, `approvers`, `allowApproversToApproveTheirOwnRuns`, `instructions`, `onTimeout` |

## Important Notes

- **Manual Approval**: `manual-approval.yml` wraps `ManualValidation@1`, which **must** be called inside a job with `pool: server`.
- **Two Service Connections**: `backendServiceConnection` authenticates `terraform init` to the remote state Storage Account; `serviceConnection` authenticates `plan`/`apply` to the target Azure subscription.
- **Entra ID Auth**: Set `backendAzureRmUseEntraIdForAuthentication: true` in `terraform-init.yml` to use Microsoft Entra ID RBAC instead of storage account access keys.
