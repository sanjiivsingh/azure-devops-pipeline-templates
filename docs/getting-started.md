# 1. Getting Started & Day-1 Setup

Follow this checklist once per Azure DevOps project/workload to make the templates work out of the box.

---

## 1.1 Install Required Azure DevOps Extensions
- **Terraform** (`TerraformInstaller@1`, `TerraformTask@5`) — required for all `terraform/` templates.
- Built-in tasks used (no extra extension needed): `ManualValidation@1`, `UseDotNet@2`, `DotNetCoreCLI@2`, `NodeTool@0`, `UsePythonVersion@0`, `Docker@2`, `AzureWebApp@1`, `KubernetesManifest@1`, `CopyFilesOverSSH@0`, `SSH@0`, `PublishPipelineArtifact@1`, `DownloadPipelineArtifact@2`.

---

## 1.2 Create Service Connections (CAF Naming Standard)

| Purpose | Recommended Name | Scope / Permissions |
|---|---|---|
| Dev Workload Deployment | `sc-azure-workload-dev` | `Contributor` (or custom) on Dev subscription/RG |
| Staging Workload Deployment | `sc-azure-workload-stg` | `Contributor` (or custom) on Staging subscription/RG |
| Prod Workload Deployment | `sc-azure-workload-prod` | `Contributor` (or custom) on Prod subscription/RG |
| Shared Terraform State | `sc-azure-tfstate-shared` | `Storage Blob Data Contributor` on state container (Entra ID) or `Contributor` on state Storage Account |
| Container Registry (ACR) | `sc-acr-shared-001` | `AcrPush` / `AcrPull` |
| VM SSH Deployment | `sc-ssh-workload-stg-001` | SSH host, port, user, and private key |

---

## 1.3 Prepare Self-Hosted Agent (`azdo-selfhosted-linux`)
Install only the tools you plan to enable:
- **Terraform**: Installed automatically by `terraform-installer.yml` (default `1.9.8`).
- **Infra Scanners** (optional per toggle): `tflint`, `trivy`, `checkov`, `gitleaks`.
- **App Runtimes** (optional per language): Node.js, .NET SDK, Python, Docker CLI.

> **Note**: `tflint --init` requires outbound network access to download provider plugins when `runTflint: true`.

---

## 1.4 Create Variable Groups (`Pipelines → Library`)
Create Variable Groups per environment (e.g., `vg-infra-dev`, `vg-infra-prod`, `vg-app-dev`, `vg-app-prod`) so pipelines stay DRY and environment-agnostic:
- **Infra Variable Group keys**: `agentPoolName`, `terraformVersion`, `azureServiceConnection`, `backendServiceConnection`, `backendResourceGroupName`, `backendStorageAccountName`, `backendContainerName`, `backendKey`, `approvers`.
- **App Variable Group keys**: `agentPoolName`, `artifactName`, `azureSubscription`, `appName`, `sshEndpoint`, `sshTargetFolder`, `containerRegistry`, `approvers`.

---

## 1.5 Configure Azure DevOps Environments & Branch Policies
1. **Environments (`Pipelines → Environments`)**: Create `dev`, `staging`, and `prod`. Add **Approvals and checks** on `staging` and `prod`.
2. **Branch Policy (`Repos → Branches → main`)**: Add a **Build Validation** policy pointing to your PR Validation pipeline ([`examples/infra/pr-validation/`](../examples/infra/pr-validation/README.md) or [`examples/app/pr-validation/`](../examples/app/pr-validation/README.md)).

---

## 1.6 Reference This Template Repository
In your workload repository's `azure-pipelines.yml`:

```yaml
resources:
  repositories:
    - repository: pipelineTemplates
      type: git
      name: PlatformEngineering/azure-devops-pipeline-templates
      ref: refs/tags/v1.0.0 # Pin to a release tag or protected branch in production
```
