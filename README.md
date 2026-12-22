# `azure-devops-pipeline-templates` (Infrastructure + Application)

A complete, modular, and parameterized Azure DevOps YAML template repository for **Infrastructure (Terraform on Azure)** and **Application CI/CD** (`.NET`, `Node.js`, `Python`, Docker, Web Apps, AKS, and VM SSH deployments), organized into **tasks**, **jobs**, and **stages**.

---

## Architecture & Repository Structure

```text
├── terraform/                           # Infrastructure (Terraform) templates
│   ├── tasks/
│   │   ├── terraform-installer.yml      # Installs pinned Terraform CLI version
│   │   ├── terraform-fmt.yml            # Runs terraform fmt -check -recursive
│   │   ├── terraform-init.yml           # Initializes azurerm backend (supports Entra ID auth)
│   │   ├── terraform-validate.yml       # Runs terraform validate
│   │   ├── terraform-plan.yml           # Generates and saves a binary tfplan file
│   │   ├── terraform-publish-plan.yml   # Publishes tfplan as a pipeline artifact
│   │   ├── terraform-download-plan.yml  # Downloads tfplan in the Apply job
│   │   ├── terraform-apply.yml          # Applies the saved tfplan
│   │   ├── terraform-tflint.yml         # TFLint best-practice linting
│   │   ├── terraform-trivy.yml          # Trivy IaC misconfiguration & CVE scan
│   │   ├── terraform-checkov.yml        # Checkov policy & compliance scan
│   │   ├── terraform-gitleaks.yml       # Gitleaks secret detection
│   │   └── manual-approval.yml          # ManualValidation@1 approval step
│   ├── jobs/
│   │   ├── tfscan.yml                   # Selective security scanning + report artifacts
│   │   ├── tfplan.yml                   # Installer -> fmt -> init -> validate -> plan -> publish
│   │   ├── tfapply.yml                  # Deployment job: installer -> init -> download -> apply
│   │   └── manual-approval.yml          # Server job (pool: server) wrapping ManualValidation@1
│   └── stages/
│       ├── scan.yml                     # Scan stage (auto-skipped if all scanners are disabled)
│       ├── plan.yml                     # Plan stage
│       ├── manual-approval.yml          # Manual Approval stage
│       ├── apply.yml                    # Apply stage
│       └── deploy-environments.yml      # Multi-environment orchestrator (${{ each env }})
│
├── application/                         # Generic Application CI/CD templates
│   ├── tasks/
│   │   ├── build-dotnet.yml             # .NET restore, build, test, publish
│   │   ├── build-node.yml               # Node.js install, lint, test, build
│   │   ├── build-python.yml             # Python setup, pip install, lint, pytest
│   │   ├── docker-build-push.yml        # Docker build & push to container registry
│   │   ├── security-scan.yml            # Trivy filesystem scan + Gitleaks secret scan
│   │   ├── publish-artifact.yml         # Generic PublishPipelineArtifact@1 wrapper
│   │   ├── download-artifact.yml        # Generic DownloadPipelineArtifact@2 wrapper
│   │   ├── azure-webapp-deploy.yml      # Deploy to Azure App Service / Function App
│   │   ├── azure-aks-deploy.yml         # Deploy Kubernetes manifests to AKS
│   │   └── vm-ssh-deploy.yml            # CopyFilesOverSSH@0 + optional SSH@0 VM deployment
│   ├── jobs/
│   │   ├── app-build-test.yml           # Build, test, security scan & publish artifact
│   │   ├── app-container-build.yml      # Docker build & push job
│   │   └── app-deploy.yml               # Deployment job (webapp, aks, vm, or custom)
│   └── stages/
│       ├── ci.yml                       # CI stage (build, test, scan, optional container build)
│       ├── cd.yml                       # Single-environment CD stage
│       └── deploy-environments.yml      # Multi-environment CD orchestrator with optional approval
│
└── examples/
    ├── consumer-project/                # Terraform stage templates from a separate repo
    ├── multi-environment-stages/        # Terraform Dev -> Staging -> Prod orchestrator
    ├── queue-time-parameters/           # UI checkboxes & dropdowns at pipeline run time
    ├── job-templates/                   # Composing job templates inside custom stages
    ├── task-templates/                  # Composing individual task templates inside custom jobs
    └── application-pipeline/            # End-to-end Application CI/CD example
```

`azure-pipelines.example.yml` shows a local single-repo Terraform pipeline consuming the stage templates.

---

## Prerequisites

1. **Azure DevOps Terraform Extension**: Required for `TerraformInstaller@1` and `TerraformTask@5` (Terraform pipelines).
2. **Azure Resource Manager Service Connections**:
   - Use CAF-aligned names (e.g., `sc-azure-workload-dev`, `sc-azure-tfstate-shared`).
   - For Terraform, `backendServiceConnection` is optional and defaults to `serviceConnection` if omitted.
3. **Remote State Storage (Terraform)**: An Azure Storage Account, container (`tfstate`), and per-environment state key.
4. **Self-Hosted Agent Tools**: Install only the scanners/runtimes you enable (`tflint`, `trivy`, `checkov`, `gitleaks`, Node, .NET, Python, Docker).
5. **Server Pool**: `ManualValidation@1` runs on Azure DevOps's built-in `pool: server` (configured automatically in the manual approval job and stage templates).

---

## How to Use This Repository

### Step 1: Reference the Template Repository
In your workload or infrastructure repository, add `resources.repositories` in `azure-pipelines.yml` (pin `ref` to a protected branch or release tag in production):

```yaml
resources:
  repositories:
    - repository: pipelineTemplates
      type: git
      name: PlatformEngineering/azure-devops-pipeline-templates # <Project>/<Repo>
      ref: refs/heads/main
```

### Step 2: Choose Terraform or Application Templates (or Both)

#### Terraform Infrastructure Pipelines
- **Stage templates (single env)**: [`examples/consumer-project/azure-pipelines.yml`](examples/consumer-project/azure-pipelines.yml)
- **Stage templates (multi-env `dev` → `staging` → `prod`)**: [`examples/multi-environment-stages/azure-pipelines.yml`](examples/multi-environment-stages/azure-pipelines.yml)
- **Queue-time UI selection (scan checkboxes + env dropdown)**: [`examples/queue-time-parameters/azure-pipelines.yml`](examples/queue-time-parameters/azure-pipelines.yml)
- **Job templates (custom stages)**: [`examples/job-templates/azure-pipelines.yml`](examples/job-templates/azure-pipelines.yml)
- **Task templates (custom jobs & steps)**: [`examples/task-templates/azure-pipelines.yml`](examples/task-templates/azure-pipelines.yml)

#### Application CI/CD Pipelines
- **End-to-end CI → Approval → CD (`dev` → `prod`)**: [`examples/application-pipeline/azure-pipelines.yml`](examples/application-pipeline/azure-pipelines.yml)
- Supports `language`: `dotnet` | `node` | `python` | `custom`, optional `buildContainer: true` (Docker build & push), `runSecurityScan` (`Trivy` + `Gitleaks`), and `deployTarget`: `webapp` | `aks` | `vm` (`CopyFilesOverSSH@0` + optional `SSH@0`) | `custom`.

---

## Key Features & Best Practices

### 1. Industry-Standard Naming Conventions

| Parameter | Naming Convention | Example |
|---|---|---|
| `serviceConnection` / `azureSubscription` | `sc-azure-<workload>-<env>` | `sc-azure-workload-dev` |
| `backendServiceConnection` | `sc-azure-tfstate-<scope>` | `sc-azure-tfstate-shared` |
| `backendResourceGroupName` | `rg-tfstate-<scope>-<region>-<num>` | `rg-tfstate-shared-eus-001` |
| `backendStorageAccountName` | `sttfstate<scope><region><num>` | `sttfstatesharedeus001` |
| `backendContainerName` | `tfstate` | `tfstate` |
| `backendKey` | `<workload>-<env>.terraform.tfstate` | `workload-dev.terraform.tfstate` |
| `environment` | `<env>` (Azure DevOps Environment) | `dev`, `staging`, `prod` |

### 2. Parameterized Security Scanning
In `terraform/stages/scan.yml` and `terraform/jobs/tfscan.yml`, toggle each tool independently (`runTflint`, `runTrivy`, `runCheckov`, `runGitleaks`). If all four are `false`, the scan stage/job is omitted automatically.

| Scanner | Enable Flag | Default | Fail Flag | Extra Options |
|---|---|---|---|---|
| **TFLint** | `runTflint` | `true` | `tflintFailOnIssues` | — |
| **Trivy** | `runTrivy` | `true` | `trivyFailOnIssues` | `trivySeverity` (`HIGH,CRITICAL`) |
| **Checkov** | `runCheckov` | `false` | `checkovFailOnIssues` | `checkovFramework`, `checkovSkipChecks`, `checkovChecks`, `checkovAdditionalOptions` |
| **Gitleaks** | `runGitleaks` | `false` | `gitleaksFailOnIssues` | `gitleaksAdditionalOptions` |

In `application/stages/ci.yml` and `application/jobs/app-build-test.yml`, `runSecurityScan: true` runs Trivy filesystem scanning and Gitleaks secret scanning.

### 3. Entra ID Backend Authentication
`terraform/tasks/terraform-init.yml` (and all Terraform plan/apply templates) supports `backendAzureRmUseEntraIdForAuthentication` (`true` or `false`, default `false`). Set `true` to use Microsoft Entra ID RBAC instead of storage account access keys.

### 4. Manual Approval Gates
- **In-pipeline gate (`ManualValidation@1`)**: Use `terraform/stages/manual-approval.yml`, `terraform/jobs/manual-approval.yml`, or `terraform/tasks/manual-approval.yml` (requires `pool: server` on the job).
- **Orchestrator flag**: Set `approvalRequired: true` on any environment in `terraform/stages/deploy-environments.yml` or `application/stages/deploy-environments.yml`.
- **Environment Approvals**: Also configure **Approvals and checks** on `staging` and `prod` Environments in the Azure DevOps UI.

---

## Troubleshooting

- **`ManualValidation@1` fails on agent pool**: Ensure the job uses `pool: server` (handled automatically by `manual-approval.yml` job and stage templates).
- **Scanner binary not found**: Install the required tool on your self-hosted agent or set its `run<Tool>` flag to `false`.
- **Cross-project repository access denied**: Authorize the template repository in Pipeline permissions and grant the build service identity Read access.
