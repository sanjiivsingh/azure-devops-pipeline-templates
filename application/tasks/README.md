# Application Tasks (`application/tasks/`)

Atomic `steps:` templates for application builds, security scanning, artifact management, and Azure deployments.

## Why Use Task Templates Directly?

- Your application has a custom build or deployment flow and you want to pick individual steps (for example, `build-node.yml` + `security-scan.yml` + `docker-build-push.yml`) inside your own job.

## Available Tasks

| Template | Purpose | Key Parameters |
|---|---|---|
| [`build-dotnet.yml`](build-dotnet.yml) | .NET restore, build, test, and publish | `dotnetVersion`, `projects`, `configuration`, `runTests`, `publishOutput`, `outputPath` |
| [`build-node.yml`](build-node.yml) | Node.js install, lint, test, and build | `nodeVersion`, `workingDirectory`, `installCommand`, `runLint`, `lintCommand`, `runTests`, `testCommand`, `buildCommand` |
| [`build-python.yml`](build-python.yml) | Python setup, pip install, lint, and pytest | `pythonVersion`, `workingDirectory`, `requirementsFile`, `runLint`, `lintCommand`, `runTests`, `testCommand` |
| [`docker-build-push.yml`](docker-build-push.yml) | Docker image build, optional Trivy image scan & push | `containerRegistry`, `repository`, `dockerfile`, `buildContext`, `tags`, `scanImage`, `imageScanFailOnIssues`, `trivySeverity`, `pushImage` |
| [`security-scan.yml`](security-scan.yml) | Trivy FS + Gitleaks secret scan | `workingDirectory`, `runTrivy`, `trivyFailOnIssues`, `trivySeverity`, `runGitleaks`, `gitleaksFailOnIssues` |
| [`publish-artifact.yml`](publish-artifact.yml) | Publishes build output as pipeline artifact | `targetPath`, `artifactName` |
| [`download-artifact.yml`](download-artifact.yml) | Downloads build artifact for deployment | `artifactName`, `downloadPath` |
| [`azure-webapp-deploy.yml`](azure-webapp-deploy.yml) | Deploys to Azure App Service / Function App | `azureSubscription`, `appName`, `appType`, `packagePath`, `slotName` |
| [`azure-aks-deploy.yml`](azure-aks-deploy.yml) | Deploys Kubernetes manifests to AKS | `azureSubscription`, `azureResourceGroup`, `kubernetesCluster`, `namespace`, `manifests`, `containerRegistry`, `imageRepository`, `imageTag` |
| [`vm-ssh-deploy.yml`](vm-ssh-deploy.yml) | Copies files & runs optional commands on a VM over SSH | `sshEndpoint`, `copyFiles`, `sourceFolder`, `contents`, `targetFolder`, `cleanTargetFolder`, `overwrite`, `runRemoteCommand`, `runOptions`, `inlineScript` |
