# 2. Terraform Pipeline Manual

Complete reference for [`infrastructure/`](../infrastructure/README.md) stages, jobs, tasks, security scanners, Entra ID backend authentication, and multi-environment scaling.

---

## 2.1 Lifecycle & Artifact Flow

```text
Scan (optional) ──► Plan (fmt + init + validate + plan) ──► Manual Approval (optional) ──► Apply (init + download tfplan + apply)
```

1. **Plan-once, apply-saved-plan**: `tfplan.yml` saves a binary `tfplan` artifact and publishes it. `tfapply.yml` downloads that exact artifact and runs `terraform apply "tfplan"`—it never generates a fresh plan.
2. **Security**: Saved plans can contain sensitive values; restrict pipeline artifact access and retention.

---

## 2.2 Choosing Your Template Layer

| Layer | Templates | Best When |
|---|---|---|
| **Stages** | `scan.yml`, `plan.yml`, `manual-approval.yml`, `apply.yml`, `deploy-environments.yml` | Standard `Scan → Plan → Approval → Apply` pipelines (90% of use cases). |
| **Jobs** | `tfscan.yml`, `tfplan.yml`, `manual-approval.yml`, `tfapply.yml` | Custom stage names or mixing Terraform jobs with custom verification jobs. |
| **Tasks** | `terraform-*.yml`, `manual-approval.yml` | Custom job definitions, custom pools, or custom steps between Terraform commands. |

---

## 2.3 Parameterized Security Scanners (`scan.yml` / `tfscan.yml`)

Toggle each scanner independently. If all four toggles are `false`, the scan stage/job is omitted automatically.

| Scanner | Toggle (`default`) | Fail Flag (`default`) | Key Options |
|---|---|---|---|
| **TFLint** | `runTflint` (`true`) | `tflintFailOnIssues` (`false`) | `artifactPrefix`, `publishScanReports` (`true`) |
| **Trivy** | `runTrivy` (`true`) | `trivyFailOnIssues` (`false`) | `trivySeverity` (`HIGH,CRITICAL`) |
| **Checkov** | `runCheckov` (`false`) | `checkovFailOnIssues` (`false`) | `checkovFramework` (`terraform`), `checkovSkipChecks`, `checkovChecks`, `checkovAdditionalOptions` |
| **Gitleaks** | `runGitleaks` (`false`) | `gitleaksFailOnIssues` (`false`) | `gitleaksAdditionalOptions` |
| **Semgrep (SAST)** | `runSemgrep` (`false`) | `semgrepFailOnIssues` (`false`) | `semgrepConfig` (`p/terraform`), `semgrepSeverity` |
| **SonarQube (SAST)** | `runSonarQube` (`false`) | `sonarWaitForQualityGate` (`false`) | `sonarMode` (`cli` \| `extension`), `sonarHostUrl`, `sonarToken`, `sonarProjectKey`, `sonarQubeServiceConnection` |
| **TruffleHog (Secrets)** | `runTrufflehog` (`false`) | `trufflehogFailOnIssues` (`false`) | `trufflehogOnlyVerified` (`false`) |

---

## 2.4 Backend Authentication & Entra ID (`terraform-init.yml`)

| Parameter | Default | Description |
|---|---|---|
| `backendServiceConnection` | `''` (falls back to `serviceConnection` in jobs/stages) | ARM service connection for the remote state Storage Account |
| `backendResourceGroupName` | *(required)* | Resource group of the state Storage Account |
| `backendStorageAccountName` | *(required)* | Name of the state Storage Account |
| `backendContainerName` | *(required)* | Blob container name (e.g., `tfstate`) |
| `backendKey` | *(required)* | State file key (e.g., `workload-dev.terraform.tfstate`) |
| `backendAzureRmUseEntraIdForAuthentication` | `false` | Set `true` to use Microsoft Entra ID RBAC instead of storage account access keys |
| `additionalInitOptions` | `''` | Extra CLI flags passed to `terraform init` |

---

## 2.5 Multi-Environment Orchestrator (`deploy-environments.yml`)

Pass an `environments` list to [`infrastructure/stages/deploy-environments.yml`](../infrastructure/stages/deploy-environments.yml) to generate `Plan_<name>`, optional `Approval_<name>`, and `Apply_<name>` stages automatically:

| Field in `environments[]` | Required | Default | Description |
|---|---|---|---|
| `name` | Yes | — | Environment identifier (`dev`, `staging`, `prod`) |
| `workingDirectory` | Yes | — | Path to root Terraform config for that environment |
| `serviceConnection` | Yes | — | Target Azure subscription service connection |
| `backendKey` | Yes | — | State file key for that environment |
| `adoEnvironment` | No | `env.name` | Azure DevOps Environment name for `deployment:` job |
| `dependsOn` | No | `[]` | Stage(s) that `Plan_<name>` waits on |
| `applyEnabled` | No | `true` | Set `false` for Plan-only environments |
| `approvalRequired` | No | `false` | Set `true` to insert `ManualValidation@1` before Apply |
| `notifyUsers` / `approvers` | No | `''` | Comma-separated approver emails/groups |
| `approvalInstructions` | No | Auto-generated | Instructions shown in the approval dialog |
| `pool` | No | Top-level `pool` | Per-environment agent pool override |
