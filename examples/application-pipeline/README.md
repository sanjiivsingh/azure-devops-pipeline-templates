# Application Pipeline Example (`examples/application-pipeline/`)

Demonstrates an end-to-end **Application CI/CD** pipeline using `application/stages/ci.yml` and `application/stages/deploy-environments.yml`.

## Why Use This Pattern?

- Standardizes build, lint, unit tests, and security scanning (`Trivy` + `Gitleaks`) in one CI stage.
- Scales deployments across `dev` and `prod` without duplicating YAML, while enforcing a `ManualValidation@1` gate before `prod`.

## How It Works

1. `application/stages/ci.yml` runs `app-build-test.yml` for Node.js (`20.x`), runs Trivy & Gitleaks, and publishes `app-artifact`.
2. `application/stages/deploy-environments.yml` loops over `environments`:
   - `dev`: deploys automatically to Azure Web App `app-workload-dev-eus-001`.
   - `staging_vm`: deploys to a VM over SSH (`deployTarget: 'vm'`) using `CopyFilesOverSSH@0` (`sshCopyFiles: true`) and restarts the service via `SSH@0` (`sshRunRemoteCommand: true`).
   - `prod`: inserts `Approval_prod` (`ManualValidation@1` on `pool: server`) before deploying to `app-workload-prod-eus-001`.

## Customization

- Switch `language` to `dotnet`, `python`, or `custom`, or set `buildContainer: true` to build and push a Docker image.
- Switch `deployTarget` to `aks` for Kubernetes manifest deployments.
