# Reusable Terraform Azure DevOps Templates

This folder provides reusable Azure DevOps YAML templates organized into **tasks**, **jobs**, and **stages**.

## Folder structure

```text
terraform/
├── tasks/
│   ├── terraform-installer.yml
│   ├── terraform-fmt.yml
│   ├── terraform-init.yml
│   ├── terraform-validate.yml
│   ├── terraform-plan.yml
│   ├── terraform-publish-plan.yml
│   ├── terraform-download-plan.yml
│   ├── terraform-apply.yml
│   ├── terraform-tflint.yml
│   └── terraform-trivy.yml
├── jobs/
│   ├── tfscan.yml
│   ├── tfplan.yml
│   └── tfapply.yml
└── stages/
    ├── scan.yml
    ├── plan.yml
    └── apply.yml
```

`azure-pipelines.example.yml` shows how to consume all three stages.

## Prerequisites

1. Azure DevOps Terraform extension providing `TerraformInstaller@1` and `TerraformTask@5`.
2. An Azure Resource Manager service connection with permissions to deploy the target resources.
3. A remote state storage account, container, and state key.
4. `tflint` and `trivy` installed on the self-hosted agent. These templates intentionally do not install scanners.
5. The agent must have network access to the TFLint plugin source when `tflint --init` runs.
6. The Terraform source must be checked into the pipeline repository.

## Backend parameter meanings

| Parameter | Example |
|---|---|
| `backendServiceConnection` | `NovemberSP` |
| `backendResourceGroupName` | `rgforstate` |
| `backendStorageAccountName` | `astorageforstate` |
| `backendContainerName` | `acontainerforstate` |
| `backendKey` | `dev.terraform.tfstate` |
| `serviceConnection` | `NovemberSP` |

The service connection and backend resource group are different values. Do not pass a resource-group name as the service connection.

## Plan/apply artifact flow

The plan job creates a saved plan at `$(Build.ArtifactStagingDirectory)/terraform-plan/tfplan` and publishes it as a Pipeline Artifact. The apply job initializes the same backend, downloads that artifact, and applies the saved plan. It does not create a fresh plan.

The saved plan is sensitive: it can contain configuration values and sensitive data. Restrict pipeline/artifact access and retention. Ensure the apply stage uses the same Terraform configuration revision, Terraform version, provider lock file, and compatible execution environment as the plan stage.

## Scanner behaviour

- TFLint and Trivy binaries must already be installed on the agent.
- TFLint runs `tflint --init` and then a recursive JSON scan.
- Trivy runs `trivy config` and emits JSON.
- `tflintFailOnIssues` and `trivyFailOnIssues` default to `false`, so findings are reported without failing the job. Set to `true` to fail on scanner non-zero exit codes / configured Trivy severity.
- Scanner execution errors can also return non-zero. If strict separation between findings and tool failures is required, refine the exit-code policy for your pinned scanner versions.

## Approval before Apply

The Apply job is an Azure DevOps **deployment job** and references the `environment` parameter (default: `dev`). Create the corresponding Azure DevOps Environment (for example, `dev` and `prod`) before running the Apply stage. Configure **Approvals and checks** on the `prod` Environment in Azure DevOps to require approval before production deployment. The approval/check is configured in the Azure DevOps UI, not in YAML. Do not rely on a YAML `condition` alone as an approval control.

## Important implementation notes

- The sample uses `TerraformTask@5`. Confirm that this task major version is available in your organization and that its input names match the installed Terraform extension version.
- The sample uses the same service connection for backend and provider authentication for simplicity. Separate them if your organization uses different identities.
- The sample path `environments/dev` is illustrative. Point `workingDirectory` to the folder containing the root Terraform configuration.
- The sample `terraform fmt -check -recursive` checks formatting from the selected working directory.
- The scan stage scans the selected working directory. If you want to scan the entire repository including all modules, set `workingDirectory` to the repository root and consider how environment-specific `.tf` files are organized.
- A saved plan can become stale if state changes between plan and apply. Terraform will reject stale plans; rerun the plan stage.

## First test

1. Copy `terraform/` into your repository.
2. Install TFLint and Trivy on the self-hosted agent.
3. Copy `azure-pipelines.example.yml` to `azure-pipelines.yml`.
4. Update the working directory, service connection, backend values, and Terraform version.
5. Run the pipeline with Apply disabled initially (remove/comment the Apply stage).
6. Verify scan reports and inspect the saved plan artifact.
7. Create the Azure DevOps Environment named in the `environment` parameter. Configure approvals/checks on `prod` before using the production stage.
8. Add/enable Apply only after confirming the plan/apply artifact flow and configuring approvals for production.


## Consuming templates from another repository

See [`examples/consumer-project/`](examples/consumer-project/) for a complete example of a separate Terraform repository referencing this template repository through an Azure DevOps repository resource. It demonstrates `resources.repositories`, the `@terraformTemplates` alias, and consumer-project working-directory configuration.
