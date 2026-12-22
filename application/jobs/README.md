# Application Jobs (`application/jobs/`)

Reusable `jobs:` templates that combine application tasks into standard CI and CD jobs.

## Why Use Job Templates?

- You want to define custom stages while reusing standardized build, container, or deployment jobs.
- You want a single `language` or `deployTarget` parameter to switch between `.NET`, `Node.js`, `Python`, `custom` builds or `webapp`, `aks`, `vm` (SSH), `custom` deployments.

## Available Jobs

| Template | Purpose | Key Parameters |
|---|---|---|
| [`app-build-test.yml`](app-build-test.yml) | Build, lint, test, security scan, and publish artifact | `language` (`dotnet` \| `node` \| `python` \| `custom`), `runtimeVersion`, `customBuildCommand`, `runTests`, `runLint`, `runSecurityScan`, `publishArtifact`, `artifactName` |
| [`app-container-build.yml`](app-container-build.yml) | Docker build & push job | `containerRegistry`, `repository`, `dockerfile`, `buildContext`, `tags`, `pushImage` |
| [`app-deploy.yml`](app-deploy.yml) | Deployment job (`deployment:`) | `environment`, `deployTarget` (`webapp` \| `aks` \| `vm` \| `custom`), `downloadArtifact`, `artifactName`, `azureSubscription`, `appName`, `kubernetesCluster`, `sshEndpoint`, `sshCopyFiles`, `sshRunRemoteCommand`, `customDeployScript` |

## How to Use

All job templates accept `jobName`, `dependsOn`, and an optional `pool` object so they can be chained within a custom stage or run on environment-specific agent pools.
