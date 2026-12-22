# 3. Application CI/CD Manual

Complete reference for [`application/`](../application/README.md) CI (`ci.yml`), CD (`cd.yml`), multi-environment orchestrator (`deploy-environments.yml`), jobs, and tasks.

---

## 3.1 CI Pipeline (`application/stages/ci.yml` & `app-build-test.yml`)

Supports `.NET`, `Node.js`, `Python`, or `custom` builds, automated linting/testing, `Trivy` + `Gitleaks` security scanning, artifact publishing, and optional Docker build & push.

| Parameter | Default | Description |
|---|---|---|
| `language` | `'node'` | `dotnet` \| `node` \| `python` \| `custom` |
| `runtimeVersion` | `''` | SDK version (`8.0.x`, `20.x`, `3.12`) |
| `workingDirectory` | `'$(System.DefaultWorkingDirectory)'` | App root directory |
| `customBuildCommand` | `''` | Bash command used when `language: 'custom'` |
| `runLint` / `runTests` | `true` / `true` | Toggle lint and unit test steps |
| `runSecurityScan` | `true` | Toggle `Trivy` FS + `Gitleaks` secret scan |
| `trivyFailOnIssues` / `gitleaksFailOnIssues` | `false` / `false` | Fail CI if vulnerabilities or secrets are detected |
| `publishArtifact` | `true` | Set `false` on PR validation pipelines |
| `artifactTargetPath` / `artifactName` | `'$(Build.ArtifactStagingDirectory)/app'` / `'app-artifact'` | Output folder and published artifact name |
| `buildContainer` | `false` | Set `true` to chain `app-container-build.yml` |
| `containerRegistry` / `imageRepository` / `imageTags` | `''` / `''` / `'$(Build.BuildId)'` | Docker build & push settings |

---

## 3.2 CD Targets (`application/stages/cd.yml` & `app-deploy.yml`)

Set `deployTarget` to match your hosting platform:

### Option A: `deployTarget: 'webapp'` (Azure App Service / Function App)
- Uses [`azure-webapp-deploy.yml`](../application/tasks/azure-webapp-deploy.yml) (`AzureWebApp@1`).
- Key parameters: `azureSubscription`, `appName`, `appType` (`webAppLinux`, `webApp`, `webAppContainer`, `functionApp`, `functionAppLinux`), `packagePath`, `slotName` (`production` or slot name).

### Option B: `deployTarget: 'aks'` (Azure Kubernetes Service)
- Uses [`azure-aks-deploy.yml`](../application/tasks/azure-aks-deploy.yml) (`KubernetesManifest@1`).
- Key parameters: `azureSubscription`, `azureResourceGroup`, `kubernetesCluster`, `namespace`, `manifests`, `containerRegistry`, `imageRepository`, `imageTag`.

### Option C: `deployTarget: 'vm'` (Virtual Machine over SSH)
- Uses [`vm-ssh-deploy.yml`](../application/tasks/vm-ssh-deploy.yml) (`CopyFilesOverSSH@0` + `SSH@0`).
- **Both steps are optional and parameterized**:
  - `sshEndpoint`: Name of the Azure DevOps SSH service connection.
  - `sshCopyFiles` (default `true`): Toggle `CopyFilesOverSSH@0` (`sshSourceFolder`, `sshContents`, `sshTargetFolder`, `sshCleanTargetFolder`, `sshOverwrite`).
  - `sshRunRemoteCommand` (default `true`): Toggle `SSH@0` (`sshInlineScript`, e.g., `sudo systemctl restart my-app`).

### Option D: `deployTarget: 'custom'`
- Runs any bash deployment script via `customDeployScript`.

---

## 3.3 Multi-Environment CD (`application/stages/deploy-environments.yml`)

Each item in `environments[]` can override `deployTarget`, `pool`, `artifactName`, and `approvalRequired: true` (inserts `ManualValidation@1` before that environment's `Deploy_<name>` stage). See [`examples/app/cd/azure-pipelines.yml`](../examples/app/cd/azure-pipelines.yml).
