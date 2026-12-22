# `azure-devops-pipeline-templates`

An enterprise-grade, modular Azure DevOps YAML template repository for **Infrastructure (Terraform on Azure)** and **Application CI/CD** (`.NET`, `Node.js`, `Python`, Docker, Web Apps, AKS, and VM SSH deployments), organized into **tasks**, **jobs**, and **stages**.

---

## Manual Navigation

| Guide | Purpose |
|---|---|
| [1. Getting Started & Day-1 Setup](docs/getting-started.md) | Extensions, Service Connections, Entra ID RBAC, Variable Groups, Self-Hosted Agents, Branch Policies |
| [2. Terraform Pipeline Manual](docs/terraform-manual.md) | `scan`, `plan`, `manual-approval`, `apply`, `deploy-environments`, Security Scanners, Backend Auth |
| [3. Application CI/CD Manual](docs/application-manual.md) | `.NET`/`Node.js`/`Python`/`custom` CI, Docker, Web App / AKS / VM SSH CD, Multi-Env Promotion |
| [4. OWASP DevSecOps Security Manual](docs/security-devsecops-manual.md) | SAST (Semgrep, SonarQube), SCA (Dependency-Check, Grype), SBOM (Syft), IaC, Secrets (Gitleaks, TruffleHog), DAST (OWASP ZAP) |
| [5. Security Tools: Know-Hows & Whys](docs/security-tools-guide.md) | What each open-source security tool does, why to choose it, and how to toggle it |
| [6. Troubleshooting & FAQ](docs/troubleshooting-and-faq.md) | `ManualValidation@1` (`pool: server`), compile-time vs runtime variables, stale plans, permissions |
| [Examples Catalog](examples/README.md) | Copy-paste-ready PR Validation, CI, and CD pipelines using `variables:` & Variable Groups |

---

## Architecture

```mermaid
flowchart LR
    subgraph Infra["infrastructure/ (IaC)"]
        IT["tasks/ (terraform-init, fmt, validate, plan, apply, destroy, tflint, trivy, checkov, gitleaks)"]
        IJ["jobs/ (tfscan, tfplan, tfapply)"]
        IS["stages/ (scan, plan, apply, deploy-environments)"]
        IT --> IJ --> IS
    end

    subgraph Common["common/ (Shared Gates)"]
        CM["manual-approval (tasks/, jobs/, stages/)"]
    end

    subgraph App["application/ (Application CI/CD)"]
        AT["tasks/ (dotnet, node, python, docker, security-scan, webapp, aks, vm-ssh)"]
        AJ["jobs/ (app-build-test, app-container-build, app-deploy)"]
        AS["stages/ (ci, cd, deploy-environments)"]
        AT --> AJ --> AS
    end
```

- **Tasks** ([`infrastructure/tasks/`](infrastructure/tasks/README.md), [`application/tasks/`](application/tasks/README.md), [`common/tasks/`](common/tasks/README.md)): Atomic `steps:` templates for maximum flexibility.
- **Jobs** ([`infrastructure/jobs/`](infrastructure/jobs/README.md), [`application/jobs/`](application/jobs/README.md), [`common/jobs/`](common/jobs/README.md)): Cohesive `jobs:` templates for custom stage layouts.
- **Stages** ([`infrastructure/stages/`](infrastructure/stages/README.md), [`application/stages/`](application/stages/README.md), [`common/stages/`](common/stages/README.md)): End-to-end `stages:` templates for rapid onboarding.

---

## 5-Minute Quickstart

1. **Reference this repository** in your workload's `azure-pipelines.yml`:

```yaml
resources:
  repositories:
    - repository: pipelineTemplates
      type: git
      name: PlatformEngineering/azure-devops-pipeline-templates
      ref: refs/heads/main # Pin to a release tag in production
```

2. **Copy a ready-to-run example** and update its `variables:` block (or link a Variable Group):

| Workload | Pipeline Type | Copy From |
|---|---|---|
| **Terraform Infra (Trunk-Based)** | PR Validation (`PR → main`) | [`examples/infra/pr-validation/azure-pipelines.yml`](examples/infra/pr-validation/azure-pipelines.yml) |
| **Terraform Infra (Trunk-Based)** | CI/CD (`main`: `Scan → Dev → Staging → Approval → Prod`) | [`examples/infra/trunk-ci-cd/azure-pipelines.yml`](examples/infra/trunk-ci-cd/azure-pipelines.yml) |
| **Terraform Infra** | On-Demand Single-Env CD Release | [`examples/infra/cd-release/azure-pipelines.yml`](examples/infra/cd-release/azure-pipelines.yml) |
| **Application (GitFlow)** | PR Validation (`develop`, `release/*`, `hotfix/*`, `main`) | [`examples/app/pr-validation/azure-pipelines.yml`](examples/app/pr-validation/azure-pipelines.yml) |
| **Application (GitFlow)** | CI (Build + Test + Scan + Artifact/Docker) | [`examples/app/ci/azure-pipelines.yml`](examples/app/ci/azure-pipelines.yml) |
| **Application (GitFlow)** | CD (`develop`→Dev, `release/*`→Staging VM/ZAP, `main`→Prod) | [`examples/app/cd/azure-pipelines.yml`](examples/app/cd/azure-pipelines.yml) |
| **Application (GitFlow)** | Combined Single-File CI + CD | [`examples/app/gitflow-ci-cd/azure-pipelines.yml`](examples/app/gitflow-ci-cd/azure-pipelines.yml) |

> Need queue-time UI checkboxes, custom job layouts, or step-level control? See [`examples/queue-time-parameters/`](examples/queue-time-parameters/README.md), [`examples/job-templates/`](examples/job-templates/README.md), and [`examples/task-templates/`](examples/task-templates/README.md).

---

## CAF Naming Standard Cheat Sheet

| Parameter | Naming Convention | Example |
|---|---|---|
| `serviceConnection` / `azureSubscription` | `sc-azure-<workload>-<env>` | `sc-azure-workload-dev` |
| `backendServiceConnection` | `sc-azure-tfstate-<scope>` (optional; falls back to `serviceConnection`) | `sc-azure-tfstate-shared` |
| `backendResourceGroupName` | `rg-tfstate-<scope>-<region>-<num>` | `rg-tfstate-shared-eus-001` |
| `backendStorageAccountName` | `sttfstate<scope><region><num>` | `sttfstatesharedeus001` |
| `backendContainerName` | `tfstate` | `tfstate` |
| `backendKey` | `<workload>-<env>.terraform.tfstate` | `workload-dev.terraform.tfstate` |
| `sshEndpoint` | `sc-ssh-<workload>-<env>-<num>` | `sc-ssh-workload-stg-001` |
| `environment` | `<env>` (Azure DevOps Environment) | `dev`, `staging`, `prod` |

---

## Repository Index

- [`docs/`](docs/README.md) — Complete Engineering Manual (Getting Started, Terraform Manual, Application Manual, Troubleshooting)
- [`infrastructure/`](infrastructure/README.md) — Infrastructure YAML templates (`tasks/`, `jobs/`, `stages/`)
- [`application/`](application/README.md) — Application CI/CD YAML templates (`tasks/`, `jobs/`, `stages/`)
- [`common/`](common/README.md) — Shared cross-cutting templates (`manual-approval`)
- [`examples/`](examples/README.md) — Copy-paste-ready PR, CI, and CD reference pipelines
